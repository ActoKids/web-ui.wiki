**Continuous Deployment is set up for the WebUI team. This page includes instructions on setting up continuous integration for WebUI files using GitHub and Travis-CI.**

Travis CI is a hosted, distributed continuous integration service used to build and test software projects hosted at GitHub.

Open source projects may be tested at no charge via travis-ci.org. Private projects may be tested at travis-ci.com on a fee basis. TravisPro provides custom deployments of a proprietary version on the customer’s own hardware.

Once integration is set up, Travis will automatically build your project and run unit tests following each commit of your project to GitHub.

**To get started with Travis CI**

Go to Travis-ci.com and Sign up with GitHub.

Accept the Authorization of Travis CI. You’ll be redirected to GitHub.

Click the green Activate button, and select the repositories you want to use with Travis CI.

Add a .travis.yml file to your repository to tell Travis CI what to do.

Pull request builds are an essential part of Travis CI. Whenever a pull request is opened on GitHub, Travis CI builds it and updates the status icon on the pull request page.

**Travis CI can automatically upload your build to Amazon S3.**

**A minimal configuration is**:

deploy:
  provider: s3
  access_key_id: "YOUR AWS ACCESS KEY"
  secret_access_key: "YOUR AWS SECRET KEY"
  bucket: "S3 Bucket"

AWS credentials can be passed in via the access_key_id and secret_access_key parameters. If these are not set, Travis will fall back on the standard AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY environment variables. If you choose to provide parameters, it is recommended that you encrypt your secret access key. One way of doing so is encrypting it with Environmental Variable in Travis itself.

**Note that deploying to S3 only adds files to your bucket, it does not remove them. If you need to remove deprecated files you can do that manually in your Amazon S3 console.**

Default bucket for dev environment in S3 where Travis CI need to deploy: ak-ui-dev-s3

Default bucket for prod environment in S3 where Travis CI need to deploy: ak-ui-prod-s3