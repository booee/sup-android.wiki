1. Add fabric code into `build.gradle`, includes additional tasks for managing key + secret as environment variables
1. Add environment variables: `FABRIC_API_SECRET` AND `FABRIC_API_KEY`
    - This is done locally and on travis
    - Pulled from account settings
1. Update `.travis.yml` script to run `cd` task instead of `build`