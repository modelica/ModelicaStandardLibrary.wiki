# Schedule

Here's the schedule for releasing MSL v4.1.0

- [X] 2024-01-12: Feature freeze, no new PRs can be opened
- [ ] 2024-01-12 to 2024-02-02: close PRs that only need a review, all other PRs are moved to 4.2.0; regression testing with Dymola against results obtained with 4.0.0 is performed 
- [x] 2024-01-23: Branch off development branch as maint/4.1.x and tagged as v4.1.0-alpha.1
- [x] 2024-02-09: Tag v4.1.0-beta.1
- [ ] 2024-02-02 - 2024-03-19 resolve issues with 4.0.0 - 4.1.0 regression testing and finalize 4.1.0 reference files
- [ ] 2024-03-19 - 2024-04-02 regression testing by tool vendors
- [ ] 2024-04-03: Maintenance tagged as v4.1.0-rc.1, announcement for voting, rerun regression testing
- [ ] 2024-04-17: start of voting (among MAP-Lib members) to accept the MSL v4.1.0-rc.1 as new MSL release
- [ ] 2024-04-24: MA approval and MSL 4.1.0 release

# Useful links

- Open pull requests: https://tinyurl.com/openpulls410
- Open issues: https://tinyurl.com/openissue410
  - Especially, open features: https://tinyurl.com/openfeatures410
  - Especially, regressions: https://tinyurl.com/regressions410
- [Overview of regression tests against 4.0.0](https://www.ltx.de/download/MA/Compare_MSL_v4.1.0/comparison_report_overview.html) run by LTX with Dymola
- [Detailed report of regression tests against 4.0.0](https://www.ltx.de/download/MA/Compare_MSL_v4.1.0/Compare/Modelica/testrun_report.html) run by LTX
- Regressions between 4.1.0 and 4.0.0, [classified by sub-library](https://github.com/modelica/ModelicaStandardLibrary/issues?q=is%3Aissue+is%3Aopen+regressions)
