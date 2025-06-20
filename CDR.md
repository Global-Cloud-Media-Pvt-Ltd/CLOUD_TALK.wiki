
# 📞 CDR API Usage

API actions to retrieve Call Detail Records (CDR) from an Asterisk-based system via the Cloud Telecom API.

---

## 🔐 Authorization

This API uses an **API Key** for authentication.

| Header Key | Description                     |
|------------|---------------------------------|
| `app-key`   | API key value from your collection |
| `tenant`    | Tenant identifier (if applicable) |

---

## 📥 Endpoint

**GET** `/cdr`

**Base URL:**
```
http://connect.cloudtelecom.lk/api/v2/cdr
```

---

## 📑 Query Parameters

| Parameter      | Type     | Description                                                                                     | Example                         |
|----------------|----------|-------------------------------------------------------------------------------------------------|---------------------------------|
| `extensions`    | string   | Comma-separated list of extensions to filter CDRs by source or destination                     | `2000,3806`                     |
| `calltype`      | string   | Comma-separated list of call types to filter (1 → Internal, 2 → Incoming, 3 → Outgoing, 4 → Transit) | `1,2,3,4`                       |
| `start_date`    | integer  | Start date in **Unix timestamp**                                                               | `1556668800`                    |
| `end_date`      | integer  | End date in **Unix timestamp**                                                                 | `1559087999`                    |
| `limit`         | string   | Pagination control in the format `start,limit`                                                 | `0,10`                          |
| `order_by`      | string   | Field name to sort results                                                                      | `calldate`                      |
| `order_type`    | string   | Sorting order — `asc` or `desc`                                                                | `desc`                          |
| `search`        | string   | Text value to search within specified fields                                                   | `answered`                      |
| `search_fields` | string   | Comma-separated fields to search the value provided by `search`                               | `disposition,source,destination`|
| `call_history`  | string   | `yes` to include call history between two numbers                                              | `yes`                           |

---

## 📝 Example Request

```
GET http://connect.cloudtelecom.lk/api/v2/cdr?extensions=2000,3806&calltype=1,2,3,4&start_date=1556668800&end_date=1559087999&limit=0,10&order_by=calldate&order_type=desc&search=answered&search_fields=disposition,source,destination&call_history=yes
```

**Headers:**

```
app-key: {{api-key}}
tenant: {{tenant}}
```

---

## 📌 Notes

- Replace `connect.cloudtelecom.lk`, `{{api-key}}`, and `{{tenant}}` with your actual values.
- `start_date` and `end_date` should be in **Unix timestamp (seconds)** format.
- Use `call_history=yes` to get the history of calls between specific extensions.

