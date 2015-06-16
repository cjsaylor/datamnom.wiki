# onboarding
Need to be onboarded enough to have http://datamnom.dev:5601/ working, see the readme on the repo to get that far first.  Then go through the sections below.

## Importing data
**Note:** We're working on improving the import data procedure, so these instructions will probably change.

1. [Download vendor file](https://github.com/Code-for-Miami/FL-vendor-data) - the 2013 data
1. Unzip and copy the data file (the really big one in the zip) to the `inbound/` folder in the project.  Make sure the name is `FY2013.txt`, to match the example configuration below.
1. Create a new file at `inbound/FY2013.json`, use the example config file contents below.  Note that this file name is currently hard-coded, but that may change soon.
1. `node bin/datamnom.js` - this should take a while (This is processing a gig of data so it takes time to import), it will import the data.  While you are waiting, you can follow the Settings section below.

**inbound/FY2013.json** Example Contents (use in step 3 above):
```json
{
	"sources" : {
		"FY2013.txt" : {
			"ingester" : "fixed-length-text",
			"lineDelimiter" : "\r\n",
			"fixLength" : 358,
			"fieldMap" : {
				"year": [0, 4],
				"account": [7, 15],
				"name": [17, 47],
				"address1": [49, 79],
				"address2": [81, 111],
				"address3": [113, 143],
				"city": [145, 161],
				"state": [162, 164],
				"zip": [165, 175],
				"payment_account": [177, 183],
				"pay_agency": [184, 224],
				"state_document_no": [226, 236],
				"payment_no": [238, 244],
				"date": [246, 256],
				"agency_document_no": [257, 263],
				"contact_phone": [265, 276],
				"object_code": [287, 292],
				"object_description": [294, 341],
				"amount": [344, 356]
			}
		}
	},
	"destinations" : {
		"elasticsearch" : {
			"index" : "flvendors",
			"defaultType" : "vendorTransaction",
			"types" : {
				"vendorTransaction": {
					"properties": {
						"year": { "type" : "integer" },
						"account": { "type" : "string" },
						"name": { "type" : "string", "index": "not_analyzed" },
						"address1": { "type" : "string" },
						"address2": { "type" : "string" },
						"address3": { "type" : "string" },
						"city": { "type" : "string", "index": "not_analyzed" },
						"state": { "type" : "string", "index": "not_analyzed" },
						"zip": { "type" : "string", "index": "not_analyzed" },
						"payment_account": { "type" : "integer" },
						"pay_agency": { "type" : "string", "index": "not_analyzed" },
						"state_document_no": { "type" : "string", "index": "not_analyzed" },
						"payment_no": { "type" : "string", "index": "not_analyzed" },
						"date": { "type" : "date" },
						"agency_document_no": { "type" : "string", "index": "not_analyzed" },
						"contact_phone": { "type" : "string", "index": "not_analyzed" },
						"object_code": { "type" : "string", "index": "not_analyzed" },
						"object_description": { "type" : "string", "index": "not_analyzed" },
						"amount": { "type" : "float" }
					}
				}
			}
		}
	}
}
```
`flvendors`
* Time-field name `date`

## Settings
Go to [Indices Settings](http://datamnom.dev:5601/#/settings/indices/?_g=()) and it should be asking for index name.

1. For pattern, enter `flvendors`
1. Time-field name `date`
1. Click **Create**
1. Click on [Discover Tab](http://datamnom.dev:5601/#/discover)
1. In top right corner, click **Last 15 Minutes**, and change the time to something like 5 years.
1. It should show a graph with bars at the top and bunch of entries below, this is the raw data.  This means it's working so far, if you don't see this then something isn't working, or the import is not far enough along yet.  If data is still importing keep in mind it won't be showing full data, but you can start playing before it is finished.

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