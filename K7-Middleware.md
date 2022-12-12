## Seznam komponent využitý v systému kramerius

**1. Vyhledávací engine [SOLR](https://solr.apache.org/) verze 8.0 a vyšší**

    * Pro instalaci je možno využít samostatného balíku dostupného [zde](https://solr.apache.org/downloads.html). 
    * V případě provozování v Dockeru nebo Kubernetes doporučujeme využít již předpřipravené image z projektu [bintami](https://bitnami.com/stack/solr) nebo [solr operator](https://solr.apache.org/operator/).  
 

**2. JVM verze 11 a vyšší**
  * Je možno využít OpenJDK případně Oracle JDK. JVM ke stažení jsou zde: [OpenJDK](https://openjdk.org/), [Oracle JDK](https://www.oracle.com/java/technologies/downloads/)

**2. Apache Tomcat verze 9.X**
  * Poznámka: Nepoužívejte prosím novější verzi tomcatu.  Mezi verzemi 9 a 10 došlo k nekompatibilním změnám, které zabraňují provozovat krameria na verzi 10. 
  * Stáhnout Apache Tomcat je možno [zde](https://tomcat.apache.org/download-90.cgi)

**3. Databáze PostgreSQL 12.X a vyšší**
  * Stáhnout databázi je možno [zde](https://www.postgresql.org/download/), případně je možno využít [docker image](https://hub.docker.com/_/postgres) nebo předpřipravené image z projektu [bitnami](https://bitnami.com/stack/postgresql/containers)   

**4. Autentizační server keycloak **
 * Server je možno stáhnout [zde](https://www.keycloak.org/downloads). Verze může být jakákoliv z volně dostupných. 



