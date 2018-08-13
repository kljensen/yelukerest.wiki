Welcome to the yelukerest wiki!

## Migrations

As of 13 Aug 2018, the [apgdiff tool does not support pg10 sequences](https://github.com/fordfrog/apgdiff/pull/228). I have a [pg10 branch](https://github.com/kljensen/apgdiff/tree/pg10) in a fork that incorporates the patch for pg10 and also the latest [subzero branch](https://github.com/kljensen/apgdiff/tree/pg10). When running `subzero migrate`, I had to noodle with their code in order to override `USE_DOCKER_IMAGE` in [env.js](https://github.com/subzerocloud/subzero-cli/blob/master/src/env.js).