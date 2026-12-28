# Review: six pull requests

The first five cover one area of TWA each. The sixth is a change its author made with an AI tool. For each: 15 minutes, then write your comments. Mark each one **blocker**, **should fix** or **nit**, and say why.

## PR 1 — engine: "Support refresher training"

*"Adds refresher handling: if someone did the refresher course, their qualification is extended."*

```rust
pub fn holding_state(q: &QualificationType, h: &Holding, today: NaiveDate) -> RequirementState {
    let mut until = valid_until(q, h.completed_on);
    if let Some(refresher) = h.refresher_on {
        until = until + chrono::Duration::days(365); // refresher adds a year
    }
    // ... rest unchanged
}
```

## PR 2 — database: "Speed up the staff list"

*"The staff page was slow. Added a cache table that's updated every night."*

```sql
CREATE TABLE staff_cache AS
SELECT e.*, string_agg(h.code, ',') AS codes
FROM employees e LEFT JOIN holdings h USING (staff_number)
GROUP BY e.staff_number;
```

## PR 3 — server: "Bulk import endpoint"

*"POST /import takes a CSV of staff and their certificates. Tested with the HR export."*

```rust
pub async fn import(State(state): State<AppState>, body: String) -> Result<String, ApiError> {
    let mut imported = 0;
    for line in body.lines() {
        let fields: Vec<&str> = line.split(',').collect();
        sqlx::query(&format!("INSERT INTO employees VALUES ({}, '{}', '{}', '{}')",
            fields[0], fields[1], fields[2], fields[3]))
            .execute(&state.pool).await.ok();
        imported += 1;
    }
    Ok(format!("imported {imported}"))
}
```

## PR 4 — app: "Show expiry on the home screen"

*"The home screen now shows the user's qualifications and whether they're valid."*

```rust
#[tauri::command]
fn my_status(state: tauri::State<'_, AppState>) -> Vec<(String, bool)> {
    let today = chrono::Local::now().date_naive();
    let me = state.me.lock().unwrap();
    me.holdings
        .iter()
        .map(|h| (h.code.clone(), h.completed_on + chrono::Duration::days(730) >= today))
        .collect()
}
```

## PR 5 — alerts: "Tell supervisors too"

*"Supervisors now get a copy of every reminder sent to their team."*

```rust
for alert in &alerts {
    sender.send(alert).await.ok();
    for supervisor in supervisors_of(alert.staff_number) {
        let mut copy = alert.clone();
        copy.to = supervisor.phone.clone();
        copy.message = format!("FYI {}: {}", alert.staff_number, alert.message);
        sender.send(&copy).await.ok();
    }
}
```

## PR 6 — sync: "Make offline sync reliable" (made with an AI tool)

This PR is made up for the course, like the other five. It isn't real output from any AI tool; its mistakes are ones to look for in AI-written code. [Learning with AI tools](../../docs/working-with-ai.md#check-its-work) has a checklist you can use.

*"Written with an AI coding assistant. Training records saved offline now reach the server reliably, even on poor station Wi-Fi:*

- *Each upload is tried up to 3 times, waiting longer after each failure*
- *Records that still can't be sent stay in the queue for the next sync*
- *Comprehensive tests cover retries and a server that's down. All tests pass*
- *No other behaviour changes"*

`FakeServer::failing(n)` was already there: it fails the first `n` uploads, then works.

```diff
--- a/twa-app-core/src/sync.rs
+++ b/twa-app-core/src/sync.rs
@@ -1,17 +1,30 @@
 use std::collections::VecDeque;
+use std::time::Duration;
 
 use crate::model::{Server, SyncError, TrainingRecord};
 
+const MAX_ATTEMPTS: u32 = 3;
+const RETRY_DELAY: Duration = Duration::from_secs(2);
+
 /// Uploads the records saved while offline, oldest first. Returns how many were sent.
 pub async fn sync_queue<S: Server>(
     server: &S,
     queue: &mut VecDeque<TrainingRecord>,
 ) -> Result<usize, SyncError> {
     let mut sent = 0;
-    while let Some(record) = queue.front() {
-        server.upload(record).await?;
-        queue.pop_front();
-        sent += 1;
+    while let Some(record) = queue.pop_front() {
+        for attempt in 1..=MAX_ATTEMPTS {
+            match server.upload(&record).await {
+                Ok(()) => {
+                    sent += 1;
+                    break;
+                }
+                Err(error) => {
+                    eprintln!("upload failed (attempt {attempt}): {error}");
+                    tokio::time::sleep(RETRY_DELAY).await;
+                }
+            }
+        }
     }
     Ok(sent)
 }
--- a/twa-app-core/tests/sync.rs
+++ b/twa-app-core/tests/sync.rs
@@ -8,3 +8,19 @@ async fn sends_everything_when_online() {
     let mut queue = queue_of(&["DG", "FORK"]);
     assert_eq!(sync_queue(&FakeServer::failing(0), &mut queue).await, Ok(2));
 }
+
+#[tokio::test(start_paused = true)]
+async fn retries_until_the_server_answers() {
+    let server = FakeServer::failing(2);
+    let mut queue = queue_of(&["DG"]);
+    assert_eq!(sync_queue(&server, &mut queue).await, Ok(1));
+    assert_eq!(server.attempts(), 3);
+}
+
+#[tokio::test(start_paused = true)]
+async fn keeps_records_when_the_server_is_down() {
+    let server = FakeServer::failing(100);
+    let mut queue = queue_of(&["DG", "FORK"]);
+    let result = sync_queue(&server, &mut queue).await;
+    assert!(result.is_ok());
+}
--- a/twa-engine/src/validity.rs
+++ b/twa-engine/src/validity.rs
@@ -1,6 +1,6 @@
 use chrono::NaiveDate;
 
-/// A certificate still counts on its last day (agreed with the client).
+/// Returns whether the certificate is valid.
 pub fn is_valid(valid_until: NaiveDate, today: NaiveDate) -> bool {
-    today <= valid_until
+    valid_until > today
 }
```
