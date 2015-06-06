# onboarding
Need to be onboarded enough to have http://datamnom.dev:5601/ working, see the readme on the repo to get that far first.  Then go through the sections below.

## Importing data
**Note:** We're working on improving the import data procedure, so these instructions will probably change.

1. [Download vendor file](https://github.com/Code-for-Miami/FL-vendor-data) - the 2014 data
1. Unzip and copy the data file (the really big one in the zip) to the `inbound/` folder in the project.  Make sure the name is `FY2014.txt` as currently it is hard coded (this will be changing soon).
1. `node bin/datamnom.js` - this should take a while, it will import the data.  While you are waiting...

## Settings
Go to (Indices Settings)[http://datamnom.dev:5601/#/settings/indices/?_g=()] and it should be asking for index name.

1. Un-check the option `Index contains time-based events`
1. For pattern, enter `flvendors` and click **create**
1. Click on [Discover Tab](http://datamnom.dev:5601/#/discover)
1. In top right corner, click **Last 15 Minutes**, and change the time to something like 2 years.
1. It should show a graph at the top and bunch of entries below, this is the raw data.  This means it's working so far, if you don't see this then something isn't working.

## First graph

1. Click on [Visualize Tab](http://datamnom.dev:5601/#/visualize/step/1?_g=(time:(from:now-2y,mode:quick,to:now)))
1. Click on **From a new search**
1. Click **Pie Chart**
1. Click **From a new search**
1. Arrow next to **slice size**, then choose **sum**
1. Click **split sizes**
1. Choose **Terms**
1. Choose **name** for field
1. Click **apply**
1. Check out who FL spends the most money on in an awesome pie chart!

[cheat mode](http://datamnom.dev:5601/#/visualize/create?type=pie&indexPattern=flvendors&_g=(time:(from:now-2y,mode:quick,to:now))&_a=(filters:!(),linked:!f,query:(query_string:(analyze_wildcard:!t,query:'*')),vis:(aggs:!((id:'1',params:(field:amount),schema:metric,type:sum),(id:'2',params:(field:name,order:desc,orderBy:'1',size:5),schema:segment,type:terms)),listeners:(),params:(addLegend:!t,addTooltip:!t,isDonut:!f,shareYAxis:!t),type:pie)))