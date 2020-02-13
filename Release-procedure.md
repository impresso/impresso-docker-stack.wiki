1. Add new release date and versions to be released to [Release history page](https://github.com/impresso/impresso-docker-stack/wiki/Release-history)
1. In every project to be released (`frontend`, `middle-layer`, `user-admin`):
    1. checkout `master`, then remove your local `develop` branch. Checkout `develop`so that you have the vey latest version of `develop`...
    1. While in develop branch set new version in `package.json` (if applicable)
    1. Do `npm install`, commit and push `develop`branch.
    1. Create a pull request `develop -> master`
    1. Merge it
    1. Check out `master`
    1. Tag `master` with new version. E.g. `git tag v2.1.0`
    1. Push tags to GitHub: `git push origin --tags`
    1. Build image tagged with version:
        1. for impresso-frontend
           
               docker build \
               -t impresso/impresso-frontend:v2.3.2 \
               --build-arg GIT_BRANCH=$(shell git rev-parse --abbrev-ref HEAD) \
               --build-arg GIT_REVISION=$(shell git rev-parse --short HEAD) .

        1. for impresso-middle-layer
          
               docker build \
               -t impresso/impresso-middle-layer:v1.3.1 \
               --build-arg GIT_BRANCH=$(shell git rev-parse --abbrev-ref HEAD) \
               --build-arg GIT_REVISION=$(shell git rev-parse --short HEAD) .

        1. for impresso-user-admin

               docker build -t impresso/impresso-user-admin:v1.2.1 .

    1. Push image to docker hub:
        1. E.g. `docker push impresso/impresso-frontend:v2.3.2`
        1. Or `docker push impresso/impresso-middle-layer:v1.3.1`
        1. Or `docker push impresso/impresso-user-admin:v1.2.1`

1. Test locally with `docker-compose`:
    1. Make sure config folder in docker-stack project contains config files for production
    1. Edit `.env` file and set components versions to corresponding versions
    1. Run `docker-compose up`
    1. Verify that the app works via [http://localhost/app](http://localhost/app)
    1. Stop docker-compose and revert changes in `.env` file: `git checkout .env`
4. On production server:
    1. Edit `.env` file and set components versions to corresponding versions
    1. Run `docker-compose pull` to get new images
    1. Run `docker-compose up -d` to restart the app
    1. Verify that the app works via [https://impresso-project.ch/app/](https://impresso-project.ch/app/)
