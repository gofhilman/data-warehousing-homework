# data-warehousing-homework

Homework solution for Data Warehousing

Problems: <https://github.com/DataTalksClub/data-engineering-zoomcamp/blob/main/cohorts/2026/03-data-warehouse/homework.md>

1. The count of records for the 2024 Yellow Taxi Data is 20,332,093.

    To upload the files, set up kestra using `docker-compose.yaml` by providing the Google Cloud Platform service account secrets in `.env_encoded`. Then run kestra flow `kestra-flows/01-gcp-kv.yaml`, `kestra-flows/02-gcp-taxi-upload.yaml`, and `kestra-flows/03-gcp-loop-taxi-upload.yaml` simultaneously by using `yellow` taxi type, `2024` year, and `01`-`06` month inputs. Then, query in BiqQuery:

    ```sql
    CREATE OR REPLACE EXTERNAL TABLE `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_ext`
    OPTIONS (
        format = 'PARQUET',
        uris = ['gs://gofhilman-zoomcamp/yellow_tripdata_2024-*.parquet']
    );

    SELECT COUNT(1) FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_ext`;
    ```

2. The estimated amount of data that will be read when this query is executed are 0 MB for the External Table and 155.12 MB for the Materialized Table.

    It can be found by continuing the previous query with:

    ```sql
    CREATE OR REPLACE TABLE `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_nonpartioned`
    AS SELECT * FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_ext`;

    SELECT COUNT(DISTINCT(PULocationID)) FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_ext`;

    SELECT COUNT(DISTINCT(PULocationID)) FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_nonpartioned`;
    ```

3. The estimated number of bytes is different because BigQuery is a columnar database, and it only scans the specific columns requested in the query. Querying two columns (PULocationID, DOLocationID) requires reading more data than querying one column (PULocationID), leading to a higher estimated number of bytes processed.

    ```sql
    SELECT PULocationID FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_nonpartioned`;

    SELECT PULocationID, DOLocationID FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_nonpartioned`;
    ```

4. There are 8,333 records that have a fare_amount of 0.

    ```sql
    SELECT COUNT(1) 
    FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_nonpartioned` 
    WHERE fare_amount = 0;
    ```

5. The best strategy to make an optimized table in Big Query if your query will always filter based on tpep_dropoff_datetime and order the results by VendorID is partition by tpep_dropoff_datetime and cluster on VendorID.

    The query to create the table:

    ```sql
    CREATE OR REPLACE TABLE `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_partioned` 
    PARTITION BY DATE(tpep_dropoff_datetime)
    CLUSTER BY VendorID AS (
        SELECT * FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_nonpartioned`
    );
    ```

6. The estimated bytes processed are 310.24 MB for non-partitioned table and 26.84 MB for the partitioned table.

    ```sql
    SELECT DISTINCT VendorId
    FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_nonpartioned`
    WHERE DATE(tpep_dropoff_datetime) BETWEEN '2024-03-01' AND '2024-03-15';

    SELECT DISTINCT VendorId
    FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_partioned`
    WHERE DATE(tpep_dropoff_datetime) BETWEEN '2024-03-01' AND '2024-03-15';
    ```

7. The data stored of the external table is stored in GCP Bucket.

8. It is NOT a best practice in Big Query to always cluster your data.

9. There are 0 byte estimation for the query process because the query just simply refers to the table metadata.

    ```sql
    SELECT COUNT(*) FROM `even-lyceum-282418.zoomcamp.yellow_tripdata_2024_nonpartioned`;
    ```
