<!-- Dependencies for Hive-metastore. Please obtain using maven. -->
mvn dependency:get -Dartifact=org.apache.hadoop:hadoop-aws:3.1.0
mvn dependency:get -Dartifact=software.amazon.awssdk:bundle:1.12.367
mvn dependency:get -Dartifact=com.mysql:mysql-connector-j:9.4.0