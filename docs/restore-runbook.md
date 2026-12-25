# docs/restore-runbook.md  (the shape - yours will be longer)
 
## 0. Before you touch anything
   - note the current time (UTC) and what you believe was lost
   - take a snapshot of the CURRENT state, broken as it is:
     aws rds create-db-snapshot \
       --db-instance-identifier group3a-tasks \
       --db-snapshot-identifier group3a-pre-restore-$(date +%Y%m%d%H%M)
     you may need it if the restore goes wrong
 
## 1. What can we restore to?
   aws rds describe-db-instances --db-instance-identifier group3a-tasks \
     --query 'DBInstances[0].{earliest:EarliestRestorableTime,
                              latest:LatestRestorableTime}'
 
## 2. Restore to a point just before the damage
   # NOTE: this creates a NEW instance. The old one is untouched.
   aws rds restore-db-instance-to-point-in-time \
     --source-db-instance-identifier group3a-tasks \
     --target-db-instance-identifier group3a-tasks-restored \
     --restore-time 2027-05-18T14:32:00Z \
     --db-subnet-group-name group3a-db-subnets \
     --vpc-security-group-ids sg-0abc123 \
     --no-multi-az --db-instance-class db.t4g.micro
 
   aws rds wait db-instance-available \
     --db-instance-identifier group3a-tasks-restored
   # ^ this is where the 10-20 minutes goes. START THE CLOCK AT STEP 0.
 
## 3. Check the data is actually right BEFORE repointing anything
   psql "postgresql://tasks:***@<new-endpoint>:5432/tasks" \
     -c "select count(*), max(created_at) from tasks;"
 
## 4. Repoint the application
   # the endpoint changed, so the task definition must change
   ...your actual steps here...
 
## 5. Verify from the outside
   curl http://<your-alb>/api/tasks | head
   # and open the page. Row count matches step 3.
 
## 6. Stop the clock. Write down both numbers.


# take a logical dump - cheap, fast, and yours to keep
pg_dump "postgresql://tasks:***@<endpoint>:5432/tasks" \
  --table=tasks --data-only --column-inserts > backup-tasks-$(date +%s).sql
 
# ... disaster ...
psql "postgresql://tasks:***@<endpoint>:5432/tasks" \
  -c "delete from tasks where id > 10;"
 
# restore just that table, in seconds
psql "postgresql://tasks:***@<endpoint>:5432/tasks" < backup-tasks-1747573920.sql
 
# verify
psql "postgresql://tasks:***@<endpoint>:5432/tasks" \
  -c "select count(*) from tasks;"
