
Building a Hive Image
======================

Building a *Hive Metastore* image involves installing core hadoop dependencies 
and any additional JDBC Drivers. The provided *Containerfile* shows this and 
allows for the source repository to be provided as a build argument to 
Docker. This is recommended as the Apache site heavily rate-limits connections.

An example build command:
```bash
repo="https://$HOSTNAME/pub"
image_repo="quay.io/$USER"

docker build . --rm \
  --build-arg hadoop_uri=${repo}/hadoop \
  --build-arg hive_uri=${repo}/hive \
  --build-arg pgsql_uri=${repo}/pgsql \
  --build-arg aws_sdk_uri=${repo}/aws-java-sdk-bundle \
  -f Containerfile \
  -t ${image_repo}/hive:v3.1.3-mimas-2612.12
```

## Prebuilt Hive Images

|  Name   |  Version / Image Tag  |  Image Base     | Java Ver | AWS SDK  | Hadoop  | Pg JDBC |
|---------|-----------------------|-----------------|----------|----------|---------|---------|
| mimas   | v3.1.3-mimas-2612.12  | zulu-openjdk    |  21-jdk  | 2.55.16  |  3.4.1  | 42.7.13 |
| aegir   | v3.1.3-aegir-2610.19  | zulu-openjdk    |  21-jdk  | 2.54.19  |  3.4.1  | 42.7.13 |
| skoll   | v3.1.3-skoll-2608.07  | zulu-openjdk    |  21-jdk  | 2.46.21  |  3.4.1  | 42.7.13 |
| ymir    | v3.1.3-ymir-2605.13   | zulu-openjdk    |  21-jdk  | 2.41.31  |  3.4.1  | 42.7.5  |
| fenrir  | v3.1.3-fenrir-2602.19 | zulu-openjdk    |  21-jdk  | 2.41.31  |  3.4.1  | 42.7.5  |
| mimas   | v3.1.3-mimas-2601.20  | zulu-openjdk    |  21-jdk  | 2.41.12  |  3.4.1  | 42.7.5  |
