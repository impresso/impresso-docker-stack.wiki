1. Add new release date and versions to be released to [Release history page](https://github.com/impresso/impresso-docker-stack/wiki/Release-history)
1. In every project to be released (`frontend`, `middle-layer`, `user-admin`):
    1. Pull develop branch, increment version in `package.json` (if applicable)
    1. Do `npm install`, commit and push `develop` branch.
    1. Create a pull request `develop -> master`. Name it with new version. Merge it **without squashing**
    1. Check out and pull `master`, tag it with new version, e.g. `git tag v2.1.0`
    1. Push tags to GitHub: `git push origin --tags`
    1. Github Actions will build and push new images to docker hub. It may take up to 10 minutes.

1. Test locally with `docker-compose`:
    1. Make sure config folder in docker-stack project contains config files for production
    1. Edit `.env` file and set components versions to corresponding versions
    1. Run `docker-compose pull` and then `docker-compose up`
    1. Verify that the app works via [http://localhost/app](http://localhost/app)
    1. Stop docker-compose and revert changes in `.env` file: `git checkout .env`
1. On production server:
    1. Edit `.env` file and set components versions to corresponding versions
    1. Run `docker-compose pull` to get new images
    1. Run `docker-compose up -d` to restart the app
    1. Verify that the app works via [https://impresso-project.ch/app/](https://impresso-project.ch/app/)
