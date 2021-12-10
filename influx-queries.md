
curl --request POST \
  http://localhost:8086/api/v2/query?org=home  \
  --header 'Authorization: Token qsre3LsfdU7I12wvK_JKzEtJ6JQU8TKgrGqioqDrjc2ZOcD5m7MYGyUgjgdrf9PCjQTkDEmrJS2iEmv8GkYb0g==' \
  --header 'Accept: application/csv' \
  --header 'Content-type: application/vnd.flux' \
  --data 'from(bucket: "environment")
        |> range(start: -12h)
        |> filter(fn: (r) => r["_measurement"] == "mqtt_consumer")
        |> filter(fn: (r) => r["host"] == "ubuntu")
        |> filter(fn: (r) => r["topic"] == "environment/51/temp")
        |> aggregateWindow(every: 2h3ms, fn: mean, createEmpty: false)
        |> yield(name: "mean")'
