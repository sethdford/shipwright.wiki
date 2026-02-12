The plan is ready for your review. It covers:

1. **Modifying `sw-doctor.sh`** — adding Section 14 (Dashboard) with Bun runtime, dashboard file, and port 8767 checks
2. **Creating `sw-doctor-test.sh`** — 7 test cases covering all paths (found/missing/skip)
3. **Updating `package.json`** — registering the new test suite

The main correction from the issue: the dashboard actually uses **port 8767** (not 3000 as the issue states).
