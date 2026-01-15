```mermaid
sequenceDiagram
    participant P as ParallelProcess (Orchestrator)
    participant I as Iterator (Batching PIDs)
    participant W as Worker (CDK/SimpleCopyWorker)
    participant HC as HttpClient (Apache)
    participant SrcS as Source Solr
    participant SXU_Raw as SolrXMLUtils (Raw XML -> Map)
    participant T as SourceToDestTransform (Mapper)
    participant URS as UpdateRuleService (XML Rules -> Map)
    participant SXU_Map as SolrXMLUtils (Map -> Solr XML)
    participant DstS as Destination Solr

    Note over P,DstS: 1. Inicializace & Dávkování
    P->I: getNextBatchOfPIDs(batchSize)
    I-->P: List<PID> (dávka)
    P->W: createWorker(List<PID>, client, transform, rules)
    activate W
    W->W: config(workerElm)
    Note over W: Worker načte: <br>- FL pro Source Solr <br>- Transformátor <br>- XML pravidla (onIndex/onUpdate) pro URS
    W->W: run()
    
    loop pro každou dávku PID
        W->W: preparePIDsForFetch(subListPIDs)

        Note over W,SrcS: 2. Získání dat ze zdroje (I/O)
        W->HC: executeGet(sourceSolrURL + "?q=pid:(...)&fl=<FIELDLIST>")
        activate HC
        HC->SrcS: GET /solr/select
        SrcS-->HC: RAW Solr XML Response
        HC-->W: RAW Solr XML Response
        deactivate HC

        Note over W,T: 3. Konverze & Transformace (Data Layer)
        W->SXU_Raw: parseRawSolrXmlToMap(rawXmlResponse)
        activate SXU_Raw
        SXU_Raw-->W: List<Map<String, List<String>>> (Source Documents)
        deactivate SXU_Raw

        loop pro každý Source Document Map
            W->T: transform(sourceDocumentMap)
            activate T
            T-->W: Map<String, List<String>> (Transformed Document)
            deactivate T
            W->URS: applyRulesToMap(transformedDocument, onIndexXmlRules, onUpdateXmlRules)
            activate URS
            Note over URS: Aplikace pravidel (remove, set, add) na Mapu
            URS-->W: Map<String, List<String>> (Final Document for Solr Update)
            deactivate URS
            W->W: collectFinalDocuments()
        end

        Note over W,DstS: 4. Indexace (I/O)
        W->SXU_Map: convertMapToSolrUpdateXml(listOfFinalDocuments)
        activate SXU_Map
        SXU_Map-->W: Solr Update XML (<add><doc>...</doc></add>)
        deactivate SXU_Map

        W->HC: executePost(destinationSolrURL + "/update", solrUpdateXml)
        activate HC
        HC->DstS: POST /solr/update
        DstS-->HC: HTTP 200 OK
        HC-->W: HTTP 200 OK
        deactivate HC
        W->W: updateStatistics()
    end
    W-->P: finishedNotification()
    deactivate W
```