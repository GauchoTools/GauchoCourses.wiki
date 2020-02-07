The project is structured as two Maven modules, `frontend` and `backend`. These modules can be built and run individually, or as one large unit.

## Full Build

Running `mvn install` from the root directory will test and build both the frontend and backend projects into a single, executable JAR file. If any test cases fail, the build will also fail.

### Backend Build

TODO

### Frontend Build

The Vue frontend is built using [Webpack]() and the resulting static files are copied into the `backend/resources/`.

## Continuous Integration

Every Pull Request opened to the master branch will test and build the full build. If the tests fail or the project does not compile, the Pull Request will not be allowed to merge. 

It is suggested to open a Pull Request early, and commit and push often. This will find breaking changes faster, and save time in your development cycle since you won't have to run the tests yourself.

## Continuous Delivery

When a PR is merged into master, a final build is kicked off and deployed to a staging slot on the Azure App Service.