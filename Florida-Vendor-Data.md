# onboarding
Need to be onboarded enough to have http://datamnom.dev:5601/ working, see the readme on the repo to get that far first.  Then:

1. [Download vendor file](https://github.com/Code-for-Miami/FL-vendor-data) - the 2014 data
2. Unzip and copy the data file (the really big one in the zip) to the `inbound/` folder in the project.  Make sure the name is `FY2014.txt` as currently it is hard coded (this will be changing soon).
3. `node bin/datamnom.js` - this should take a while, it will import the data.  While you are waiting...
4. Go to (Indices Settings)[http://datamnom.dev:5601/#/settings/indices/?_g=()] and it should be asking for index name.
 * Un-check the option `Index contains time-based events`
 * In the input, enter `flvendors` and click **create**

**Note:** We're working on improving the import data procedure, so these instructions will probably change.