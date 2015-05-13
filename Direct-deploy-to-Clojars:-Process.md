
## **Purpose**
[cljsjs/packages](https://github.com/cljsjs/packages) requires you to fork and branch their repo [see creating packages](https://github.com/cljsjs/packages/wiki/Creating-Packages) and then submit a PR for your branch e.g. `pako` This introduces some friction and lag into the process, so if you have a package that requires frequent updates like [raygun4js](https://github.com/MindscapeHQ/raygun4js), it makes more sense to use the cljsjs/packages build chain and deploy directly to [clojars](https://clojars.org). The cljsjs/packages build chain is primarily [boot](https://github.com/boot-clj/boot) , [bootlaces](https://github.com/adzerk-oss/bootlaces) and [boot-cljsjs](https://github.com/cljsjs/boot-cljsjs).

Using the same build chain and deploying directly to clojars makes your package immediately available and also doesn't annoy the cljsjs/packages maintainers servicing constant PRs. If you choose this route, it does not prevent you from submitting a PR to cljsjs/packages periodically but keep in mind the project dependencies will differ slightly e.g.
`[cljsjs/raygun4cljs "1.18.3-0"]` vs `[raygun4cljs "1.18.3-0"]`

## Prerequisites
- working boot environment [see install](https://github.com/boot-clj/boot)

## Process
- clone or pull latest master of this repo (seems the boot `push-release` requires a clean master)
- create/update files in a package subfolder e.g. pako or raygun4cljs as per normal steps and rules in [cljsjs/packages](https://github.com/cljsjs/packages/wiki/Creating-Packages)<br>In your build.boot you are likely downloading development & minified variants of the library either in zip or pure js form. Don't forget to download them in some temporary space and calculate new `md5sum` for each so that you can update the relevant :checksum in the build.boot task.
- test the build locally from within package folder e.g. /raygun4cljs do:<br>`boot package build-jar`<br>and you should see something like:
```
    Downloading raygun.js
    Downloading raygun.min.js
    Sifting output files...
    Sifting output files...
    Writing deps.cljs
    Writing pom.xml and pom.properties...
    Writing raygun4cljs-1.18.2-1.jar...
    Installing raygun4cljs-1.18.2-1.jar...
    Updating latest Clojars version in README.md...
```
At this point you can test your own project dependencies are satisfied and your project should compile. You will not see any download as the build project automatically installs the jar and other assets into your local maven repository `~/.m2/repository/<your-project-namespace>/`

*When you are happy with the results you can deploy to clojars as follows:*

- note above that the build process actually updates the README.md with version, so even if you had a clean repo you will need to make sure all files are added to git see `git status` and committed so that you have a clean repository.
- to deploy to clojars add `push-release` to your build command `boot package build-jar push-release`
You will be asked for your clojars account credentials username & password and gpg passphrase to sign the package/jar with. This requires you to have created a gpg key previously and added it to your clojars account profile. Note you only need a `sign only` gpg key but I'm sure other forms are fine too. See your distro for creating keys e.g. [ubuntu here](https://help.ubuntu.com/community/GnuPrivacyGuardHowto) or [more general](http://keyring.debian.org/creating-key.html) The output looks like this:
```
~/source/packages/raygun4cljs$ boot package build-jar push-release
Downloading raygun.js
Downloading raygun.min.js
Sifting output files...
Sifting output files...
Writing deps.cljs
Writing pom.xml and pom.properties...
Writing raygun4cljs-1.18.2-1.jar...
Installing raygun4cljs-1.18.2-1.jar...
CLOJARS_USER and CLOJARS_PASS were not set; please enter your Clojars credentials.
Username: day8-clojure@stuartmitchell.com
Password: 
Signing raygun4cljs-1.18.2-1.jar...
Denis Johnson <denis.johnson@day8.com.au>
GPG passphrase: 
Deploying raygun4cljs-1.18.2-1.jar...
Creating tag 1.18.2-1...
```
If you get this far, do a little dance as you have successfully deployed to clojars. 