# Reference results for MSL v4.0.0

Reference results for Modelica and ModelicaTest will are available from the v4.0.0-beta.2 branch of the private repository [MAP-LIB_ReferenceResults](https://github.com/modelica/MAP-LIB_ReferenceResults). They have been generated with Dymola 2020x and MSL v4.0.0-beta.2.

If you do not require the MAT files containing all simulation variables or in order to save bandwith and disk storage, you can set `GIT_LFS_SKIP_SMUDGE` when cloning to skip the files from Git LFS, e.g.,

```
GIT_LFS_SKIP_SMUDGE=1 git clone --branch v4.0.0-beta.2 --depth 1 https://github.com/modelica/MAP-LIB_ReferenceResults
```

# Reference results for MSL v3.2.3

Reference results for Modelica and ModelicaTest are available from the v3.2.3 branch of the private repository [MAP-LIB_ReferenceResults](https://github.com/modelica/MAP-LIB_ReferenceResults). They have been generated with Dymola 2019 and MSL v3.2.3-rc.2.

If you do not require the MAT files containing all simulation variables or in order to save bandwith and disk storage, you can set `GIT_LFS_SKIP_SMUDGE` when cloning to skip the files from Git LFS, e.g.,

```
GIT_LFS_SKIP_SMUDGE=1 git clone --branch v3.2.3 --depth 1 https://github.com/modelica/MAP-LIB_ReferenceResults
```

# Reference results for MSL v3.2.1 and v3.2.2

Reference results for Modelica and ModelicaTest are available:
* on MA server with SSH login: [Access info](https://svn.modelica.org/projects/RegressionTesting/AccessInfo/read-access/README.html)
* on [SVN](https://svn.modelica.org/projects/RegressionTesting/ReferenceResults/MSL/trunk/) (only CSV, not MAT files) 

They have been generated first with Dymola 2014 FD01 and MSL v3.2.1+build.4. Updates and new examples/results have been added for MSL v3.2.2+build.0-beta.2 (using Dymola 2017 Dev 4).
