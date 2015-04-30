
## **Purpose**
[cljsjs/packages](https://github.com/cljsjs/packages) requires you to fork and branch their repo [see creating packages](https://github.com/cljsjs/packages/wiki/Creating-Packages) and then submit a PR for your branch e.g. `pako` This introduces some friction and lag into the process, so if you have a package that requires frequent updates like [raygun4js](https://github.com/MindscapeHQ/raygun4js), it makes more sense to use the cljsjs/packages build chain and deploy directly to [clojars](https://clojars.org). The cljsjs/packages build chain is primarily [boot](https://github.com/boot-clj/boot) , [bootlaces](https://github.com/adzerk-oss/bootlaces) and [boot-cljsjs](https://github.com/cljsjs/boot-cljsjs).

Using the same build chain and deploying directly to clojars makes your package immediately available and also doesn't annoy the cljsjs/packages maintainers servicing constant PRs. If you choose this route, it does not prevent you from submitting a PR to cljsjs/packages periodically but keep in mind the project dependencies will differ slightly e.g.
`[cljsjs/raygun4cljs "1.18.2-0"]` vs `[org.clojars.day8/raygun4cljs "1.18.2-0"]`

## Prerequisites
- clone or pull latest master of this repo
- working boot environment [see install](https://github.com/boot-clj/boot)

**WIP** ...