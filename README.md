# AWS-Re-Start-Lab-ServerlessPipeline
Hands-on lab building an automated, event-driven serverless reporting pipeline on AWS using Amazon EventBridge, two AWS Lambda functions (with a custom Layer and VPC access), AWS Systems Manager Parameter Store, an EC2 MariaDB/MySQL database, and Amazon SNS.

**Services used:** AWS Lambda (Event Functions) · Lambda Layers · Amazon EventBridge · Amazon SNS · AWS IAM · Amazon VPC · EC2 (LAMP / MariaDB) · Systems Manager Parameter Store · CloudWatch Logs

> **Program:** AWS re/Start (Cohort 5) — Organized by **Forward College**  
> **Lab:** Lab 178 — Working with AWS Lambda (Automated Daily Sales Report)  
> **Completed:** December 2026 | **Region:** `us-west-2` (Oregon)  
> **Note:** Documentation-only portfolio walkthrough (no source code posted).

---

1. Reviewed the overall serverless pipeline architecture connecting EventBridge, two Lambda functions (`salesAnalysisReport` and `salesAnalysisReportDataExtractor`), `Cafe VPC`, the EC2 MariaDB/MySQL database, and Amazon SNS email delivery.
<img width="756" height="410" alt="AA" src="https://github.com/user-attachments/assets/ebadc98a-9606-4145-a8c4-8722cfdda04b" />
<br><br>

2. Uploaded `pymysql-v3.zip` (`105.45 KB`) to create the custom `pymysqlLibrary` Lambda Layer (`x86_64`, Python 3.13) so the database driver can be reused without bundling it inside the function package. *(Python 3.9 was retired, so Python 3.13 was used across both the layer and function.)*
<img width="1726" height="880" alt="BB" src="https://github.com/user-attachments/assets/cf1aa812-e04a-4427-91d3-9df4b550da7a" />
<br><br>

3. Created the `salesAnalysisReportDataExtractor` Event Function on AWS-managed Python 3.13 and assigned the pre-configured `salesAnalysisReportDERole` IAM execution role under Additional settings.
<img width="1726" height="880" alt="CC" src="https://github.com/user-attachments/assets/2bcf71e9-5429-4b0a-9731-3472dc32c1f2" />
<br><br>

4. Opened the newly provisioned `salesAnalysisReportDataExtractor` function showing the default `lambda_function.py` template and `Layers (0)` before attaching the custom library.
<img width="1726" height="880" alt="DD" src="https://github.com/user-attachments/assets/44fa3183-6878-4f28-a047-c6e4891885e3" />
<br><br>

5. Used the new VS Code-style code editor's **Update** dropdown to upload `salesAnalysisReportDataExtractor-v3.zip`, attached the `pymysqlLibrary` layer (`Layers (1)`), and configured the handler as `salesAnalysisReportDataExtractor.lambda_handler`.
<img width="1726" height="880" alt="EE" src="https://github.com/user-attachments/assets/0ebdb28e-6978-42f6-b544-52abf495f2e7" />
<br><br>

6. Connected `salesAnalysisReportDataExtractor` to `Cafe VPC`, `Cafe Public Subnet 1`, and `CafeSecurityGroup` so it can reach the database—noticing only TCP ports `80` and `22` were allowed inbound (port `3306` missing).
<img width="1881" height="896" alt="FF" src="https://github.com/user-attachments/assets/c0a2296a-e7e7-4221-91db-1f7404f30969" />
<br><br>

7. Ran the first test (`SARDETestEvent`) and encountered a `Runtime.ExitError` (`971.45 ms`, `70 MB / 128 MB`) because the placeholder `<value of /cafe/dbUrl ...>` text was left inside the test event JSON.
<img width="1881" height="896" alt="GG" src="https://github.com/user-attachments/assets/82624289-58d3-4481-857d-979bd6a56a4f" />
<br><br>

8. Opened `CafeSecurityGroup` inbound rules to add a `MySQL/Aurora` (TCP `3306`) rule using **Custom** source rather than `0.0.0.0/0` to avoid exposing the database publicly.
<img width="1881" height="896" alt="H" src="https://github.com/user-attachments/assets/461dad43-362c-4f23-8123-dd67b6ed1c32" />
<br><br>

9. Diagnosed a second test failure (`1252.49 ms`, `71 MB / 128 MB`) by inspecting the `Event JSON` payload and confirming the `<value of /cafe/...>` wrapper text still surrounded all four database parameters.
<img width="1881" height="896" alt="II" src="https://github.com/user-attachments/assets/201fb2d5-1a71-4d5e-8a5d-810b58fe87af" />
<br><br>

10. Verified the updated `CafeSecurityGroup` inbound rules inside Lambda, now showing TCP port `3306` allowed strictly via a self-referencing source (`CafeSecurityGroup` → `CafeSecurityGroup`).
<img width="1881" height="896" alt="JJ" src="https://github.com/user-attachments/assets/ae8051c6-6602-43c3-8ec5-c7599dc0c751" />
<br><br>

11. Re-ran `SARDETestEvent` with clean JSON parameters and port `3306` open—returning `statusCode: 200` with an empty `body: []` (`380.77 ms`, `71 MB / 128 MB`) because no orders had been placed yet.
<img width="1881" height="896" alt="KK" src="https://github.com/user-attachments/assets/eb2dae62-17ef-4b8e-88f0-b57a2643f786" />
<br><br>

12. Placed Order #1 on the Café web app (`4 × Strawberry Tart`, `$14.00`) and re-tested `SARDETestEvent`, returning the exact order data in **`50.90 ms`** (warm start, ~7.5× faster than the cold start).
<img width="1881" height="976" alt="LL" src="https://github.com/user-attachments/assets/546b299b-4c73-4ff4-ad73-406742e58629" />
<br><br>

13. Created the `salesAnalysisReportTopic` Standard SNS topic (`Display name: SARTopic`) and confirmed the Email subscription for report delivery.
<img width="1891" height="976" alt="MM" src="https://github.com/user-attachments/assets/d1bbb4c9-cc3d-4008-a622-1845c563b705" />
<br><br>

14. Connected to the EC2 CLI Host via EC2 Instance Connect and ran `aws lambda create-function` to deploy `salesAnalysisReport` (`python3.13`, `salesAnalysisReport-v2.zip`, `salesAnalysisReportRole`), confirming `"State": "Pending"`.
<img width="1909" height="971" alt="N" src="https://github.com/user-attachments/assets/8c3bfc53-127a-4f04-b669-4b6a17fdbdcd" />
<br><br>

15. Tested `salesAnalysisReport` (`SARTestEvent`) after setting the `topicARN` environment variable and hit `Sandbox.Timeout` at the default `3.00 sec` limit (`94 MB / 128 MB`) during the cold-start chained calls.
<img width="1909" height="971" alt="OO" src="https://github.com/user-attachments/assets/297c5c28-d1c9-4b4f-b0e8-d713af76366d" />
<br><br>

16. Increased the function timeout from `3 sec` to `15 sec` and re-ran `SARTestEvent`—succeeding in **`3647.28 ms`** (`95 MB / 128 MB`) with `statusCode: 200` and `"Sale Analysis Report sent."`.
<img width="1909" height="971" alt="PP" src="https://github.com/user-attachments/assets/b9825e35-fa31-4549-a8b0-d89970229879" />
<br><br>

17. Verified the **Daily Sales Analysis Report** email arrived from `SARTopic` at **2:26 PM** after the manual `SARTestEvent` run, displaying **Product Group: Pastries — Strawberry Tart: 4**.
<img width="550" height="550" alt="RR" src="https://github.com/user-attachments/assets/e94b9e88-ea8f-41b4-86ad-49c498a8b63f" />
<br><br>

18. Added the `EventBridge (CloudWatch Events)` trigger `salesAnalysisReportDailyTrigger` (`Rule state: ENABLED`) to invoke the report on a Mon–Sat cron schedule (`cron(35 6 ? * MON-SAT *)` for testing; `cron(0 20 ? * MON-SAT *)` for 8 PM UTC production).
<img width="1909" height="971" alt="QQ" src="https://github.com/user-attachments/assets/cf77ebff-adaa-4acf-bc05-2c542b9b6890" />
<br><br>

19. Confirmed the automated **Daily Sales Analysis Report** email arrived right on schedule at **Dec 26, 2026 at 2:35 PM MYT** (`06:35 UTC`), proving the full EventBridge → Lambda → VPC/DB → SNS pipeline end to end.
<img width="550" height="550" alt="SS" src="https://github.com/user-attachments/assets/6f848acf-edc9-43e5-a980-ba46fbd0d0e6" />
<br><br>







