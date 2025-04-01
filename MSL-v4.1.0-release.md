# Schedule

Here's the schedule for releasing MSL v4.1.0

- [X] 2024-01-12: Feature freeze, no new PRs can be opened
- [X] 2024-01-12 to 2024-02-02: close PRs that only need a review, all other PRs are moved to 4.2.0; regression testing with Dymola against results obtained with 4.0.0 is performed 
- [X] 2024-01-23: Branch off development branch as maint/4.1.x and tagged as v4.1.0-alpha.1
- [X] 2024-02-09: Tag v4.1.0-beta.1
- [X] 2024-02-02 - 2025-03-11 resolve issues with 4.0.0 - 4.1.0 regression testing, resolve bugs, and finalize 4.1.0 reference files
- [X] 2025-03-11: Tag v4.1.0-beta.2
- [ ] 2025-03-11 - 2025-04-15 regression testing by tool vendors and library developers
- [ ] 2025-04-15: Maintenance tagged as v4.1.0-rc.1, announcement for voting by MAP-Lib members
- [ ] 2025-04-15-2025-04-29: MAP-Lib voting
- [ ] 2025-04-29: MAP-Lib approval and announcement for voting by MA
- [ ] 2025-05-06: MA approval and final MSL 4.1.0 release

# Process for handling 4.0.0 -> 4.1.0 regressions
- Reference results for 4.0.0 are stored in https://github.com/modelica/MAP-LIB_ReferenceResults/. For each model, the creation.txt file documents which simulation settings were used to generate the results
- Reference results for 4.1.0 are stored in https://github.com/modelica/MAP-LIB_ReferenceResults/tree/v4.1.0
- Regression testing is run on LTX servers, results are reported [here](https://www.ltx.de/download/MA/Compare_MSL_v4.1.0/comparison_report_overview.html), first the results obtained with the simulation settings contained in creation.txt, then the results obtained with the simulation settings of the respective version experiment annotation
- Regressions are reported by sub-library in [these issues](https://github.com/modelica/ModelicaStandardLibrary/issues?q=is%3Aissue+is%3Aopen+regressions).
- Library officers should go through each model and:
  - identify the cause of regression and document it.<br>
    Possible reasons for regressions have been created by git bisect: [Modelica](https://ltx.de/download/MA/20240409_Modelica_Regressions_git_bisect.json), [ModelicaTest](https://ltx.de/download/MA/20240409_ModelicaTest_Regressions_git_bisect.json), search the tag of the first bad commit on github, which typically points to a pull request with extensive explanation of the reasons for the difference.

  - if there is a good reason for the regression (e.g. a bug was fixed), write "@GallLeo Please update reference". LTX will update the reference files in https://github.com/modelica/MAP-LIB_ReferenceResults/tree/v4.1.0 and check the checkbox. This will be later documented in the release notes
  - if there is a need to fix the MSL code, open an issue and resolve it. It will be resolved when the fix is pushed both to master and maint/v.4.1.0, then the library officer can check the checkbox.
- When all references are resolved, tool vendors can start with their regression testing. They can already do it now using results from https://github.com/modelica/MAP-LIB_ReferenceResults/tree/v4.1.0, disregarding regressions that show up in the [regression reports](https://www.ltx.de/download/MA/Compare_MSL_v4.1.0/)

# Useful links

- Open pull requests: https://tinyurl.com/openpulls410
- Open issues: https://tinyurl.com/openissue410
  - Especially, open features: https://tinyurl.com/openfeatures410
  - Especially, regressions: https://tinyurl.com/regressions410
- [Overview of regression tests against 4.0.0](https://www.ltx.de/download/MA/Compare_MSL_v4.1.0/comparison_report_overview.html) run by LTX with Dymola
- [Detailed report of regression tests against 4.0.0](https://www.ltx.de/download/MA/Compare_MSL_v4.1.0/Compare/Modelica/testrun_report.html) run by LTX
- Regressions between 4.1.0 and 4.0.0, [classified by sub-library](https://github.com/modelica/ModelicaStandardLibrary/issues?q=is%3Aissue+is%3Aopen+regressions)
