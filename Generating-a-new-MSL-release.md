When creating a new release then these are the normal steps one should take. The guidelines below take `v4.0.0` as an example version.

## Embedded documentation

The release notes for the new version should be added to Modelica.UsersGuide.ReleaseNotes, as well as the linked modelicadifferences.html file and ResolvedGitHubIssues.pdf file.

The main page of the library documentation should also be added, with updated information.

## Manual work flow
1. Checkout the `master` branch and make sure it is in sync with the official `upstream` repository https://github.com/modelica/ModelicaStandardLibrary
   ```sh
	$ git checkout master
	$ git pull upstream
	```
2. Tag the release and also annotate the tag at the same time with some meaningful message. Do *not* push the tag yet.
	```sh
	$ git tag -a -m "Final release 4.0.0 of the Modelica Standard Library" v4.0.0
	```
3. Generate a zip archive of the tagged version. Thanks to the settings in the `.gitattributes` file this will
	- fill in place holders like `revisionId` automatically
	```sh
	$ git archive --format=zip -o /tmp/ModelicaStandardLibrary_v4.0.0.zip v4.0.0
  	```

4. Double check the created zip file and if satisfied push the tag to upstream
	```sh
	$ git push origin v4.0.0
  	```
5. The directories inside the zip archive need to be renamed:
	- `Modelica` &rarr; `Modelica 4.0.0`
	- `ModelicaServices` &rarr; `ModelicaServices 4.0.0`
	- `ModelicaReference` &rarr; `ModelicaReference 4.0.0`
6. Some test-only libraries should not be shipped with the release and need to be removed from the zip file:
	- `ModelicaTest`
	- `ModelicaTestConversion4.mo` 
	- `ModelicaTestOverdetermined.mo`
7. For final releases also the HTML help needs to be created and added. For now we used OpenModelica for this and placed it under `Modelica 4.0.0/Resources/helpOM/`.
8. In order that the `README.md` works also in the zipped up version links to file paths need to be updated. 
   E.g.,  
```diff
- ![ModelicaLibraries](Modelica/Resources/Images/UsersGuide/ModelicaLibraries.png)
+ ![ModelicaLibraries](Modelica 4.0.0/Resources/Images/UsersGuide/ModelicaLibraries.png)
```

9. Go to the [Releases](../releases) page and edit the pushed tag and add the created zip file as an asset.

## Automated generation
All the steps above can be automated using scripts provided in https://github.com/modelica-tools/msl-release.


## Online information

[doc.modelica.org](https://doc.modelica.org/) should be updated to the latest released version
