# HOWTO: Updating the Docker image when a new io.js version is released

0. **Update branches**

    _(if only the `PATCH` [SemVer](http://semver.org/) number has changed, **skip this step**)_

    When there is a change to the `MAJOR` or `MINOR` _SemVer_ numbers, we must create a new version branch. To do this, just copy the latest branch directory (e.g. `1.0/`) under a new name (e.g. `1.1/`):

        cp -r 1.0 1.1

    Also, here you can delete any branch directories which are now too old to be supported. (_Q: Do we have a deprecation policy?_)

0. **Update version**

    We have a script - `update.sh`, which automates this step. It will fetch the available released versions from <https://iojs.org/dist/> and update the version numbers in the specified branch(es) (for example, replacing occurences of `1.0.3` with `1.0.4` in the proper places):

        ./update.sh 1.0

0. **Test**

    Review the changes manually, and perform simple tests to make sure nothing obvious was broken. Example:

        cd 1.0/
        docker build -t test-iojs:latest . 
        docker build -t test-iojs:slim ./slim/ 
        docker run --rm -it test-iojs:latest iojs --version 
        docker run --rm -it test-iojs:slim iojs --version 
        docker rmi test-iojs:latest test-iojs:slim 
        cd ../

0. **Commit & create pull request** (merge it right away if you are a collabolator)

0. **Update docker library** (after the PR from the previous step has been merged)

    We have a script to help with that too, `generate-stackbrew-library.sh`. Assuming you have a fork of [docker-library/official-images](https://github.com/docker-library/official-images) cloned as a sibling to this repository:

        ./generate-stackbrew-library.sh > ../official-images/library/iojs 

    ...and send the changes to `docker-library/official-images` as a PR.