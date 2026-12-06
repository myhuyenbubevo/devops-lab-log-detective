# Submission

Fork URL: https://github.com/myhuyenbubevo/devops-lab-log-detective

## Files to commit

- [x] `analyze.sh` and `alert.sh`: your two scripts, committed to the repo

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Tell the story of the night in 5-8 lines: when did the outage start and end, which endpoint failed, and what was the peak minute? Back every claim with the command that produced it.

**Your answer:**

- The endpoint `/shorten` failed 1,112 times.- `awk '$9 >= 500 {print $7}' data/access.log | sort | uniq -c | sort -rn`.
- The outage started at 03:12 with 163 errors and ended after 03:18 (with 161 errors).
- The worst minute (peak) was at 03:15 with 187 failed
- Function - `awk '$9 >= 500 {print substr($4,14,5)}' data/access.log | sort | uniq -c`.


### Q2. Which IP is scraping Clippy and how do you know it is a bot and not a busy customer? Which IP is attacking the admin login and what evidence shows it?

**Your answer:**

- the IP 198.51.100.77 because it requests 3500 times checked with "awk '{print $1}' data/access.log | sort | uniq -c | sort -rn | head -3"
- checking the data/acces.log shows "python-requests/2.31" in the user agent instead of web browser - "grep "198.51.100.77" data/access.log | head -5"
- The IP 203.0.113.9 is attacking the admin login (`/admin/login`).
- The evidence shows 600 failed requests with HTTP status `401` (Unauthorized) within 10 minutes between 22:00 and 22:09 (found with `awk '$9 == 401 {print $1, $7, substr($4,14,5)}' data/access.log | sort | uniq -c`). 

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

== analyze.sh ==
PASS  analyze.sh exists and is executable
PASS  analyze.sh uses strict mode
PASS  output matches exactly on the incident log
PASS  output matches exactly on a different log (no hard-coding)
PASS  works on a log with no server errors at all
PASS  a missing file gives exit code 2 and a message
PASS  no argument gives a usage message and exit code 2
== alert.sh ==
PASS  alert.sh exists and is executable
PASS  2.3% errors with threshold 1% -> ALERT, exit 1
PASS  2.3% errors with threshold 5% -> OK, exit 0
PASS  quiet log with threshold 0.5% -> OK
PASS  no arguments: usage and exit code 2

ALL CHECKS PASSED (12/12)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

PASS  data/ (the generated log) is gone

TEARDOWN VERIFIED (1/1)
