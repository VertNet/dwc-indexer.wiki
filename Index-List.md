### Namespace: index-2014-03-12
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:   11639596921 (while loading 11:00 26 Mar 2014) 
* Storage limit:  268435456000
* Original limit:  10737418240
* Usage:
* Status: responsive
* 11:00 11639596921L 
* 11:26 12761579749L
* 11:48 13646012508L
* 12:59 15612212751L
* 14:20 19762280254L (quota errors started)
* 15:26 21527682718L (still increasing, but indexing has failed)

Comments: First attempt to load resulted in quota overrun at 100% capacity of the 10G originally granted. Quota increased to 250G, but loading still had quota overrun for a couple of days. Once records could be loaded again without quota overrun, cleaned the 3.03M records. Redesigned index, then started loading again 25 Mar 2014 with largest data sets first. Loaded somewhere in the neighborhood of 3M records before emitting quota errors again.

### Namespace: index-2014-02-11a
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:        107118
* Storage limit:  268435456000
* Original limit:  10737418240
* Usage: 0% (17 records)
* Status: responsive

Comments: Was originally a 10G index. Quota increased by Google. Was index-cleaned, then records loaded for testing and found responsive.

### Namespace: index-2014-02-11
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:   32023049013
* Storage limit:  268435456000
* Original limit: 268435456000
* Status: responsive

Comments: At 2014-03-26 15:39:02.603, started http://indexer.vertnet-portal.appspot.com/index-clean?index_name=dwc&namespace=index-2014-02-11 to clean out the index for re-use since index-2014-03-12 failed with quota errors at around 3M records again. 2014-03-26 22:44:40.281 Finished index-clean on index index-2014-02-11.dwc. Removed 6254379 documents.

### Namespace: index-2014-02-06
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:       7791101 (emptied of documents)
* Storage limit:  268435456000
* Original limit: 268435456000
* Usage: 0%
* Status: not responsive

Comments: Was 5.3% full with 14324192556L usage. index-cleaned but not responsive.

### Namespace: index-2014-01-10
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:   26139374438
* Storage limit:  268435456000
* Original limit: 268435456000
* Usage: 9.7% 
* Status: not responsive

### Namespace: index-2013-08-08 
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:   32455111726 (~8.5M documents)
* Storage limit:  268435456000
* Original limit: 268435456000
* Usage: 12.1%
* Status: responsive

### Namespace: index-2014-02-05a
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:     25560245
* Storage limit:  10737418240
* Original limit: 10737418240
* Usage: 0.2%
* Status: responsive

### Namespace: index-2014-02-06t
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:    400726362 (emptied of documents)
* Storage limit:  10737418240
* Original limit: 10737418240
* Usage: 0%
* Status: responsive

### Namespace: index-2014-02-06t2
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:     22070956 (emptied of documents)
* Storage limit:  10737418240
* Original limit: 10737418240
* Usage: 0%
* Status: responsive

### Namespace: index000001
* Name: dwc
* Date: 2014-03-26 11:26
* Storage usage:   32058766453
* Storage limit:  268435456000
* Original limit: 268435456000
* Usage: 11.9% 
* Status: responsive

### Namespace: (None)
* Name: dwc_search
* Date: 2014-03-26 11:26
* Storage usage:    684574297
* Storage limit:  10737418240
* Original limit: 10737418240
* Usage: 6.4%
* Status: responsive