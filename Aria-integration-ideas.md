## Spec questions
* Current style, user driven, acceptable?
* How can/should authorise person linking?
* DLS side (possible other facilities) multiple rows might have same orcid? Same person but multiple accounts for data security reasons.

## Architecture

### A – Aria Master, UAS slave, non-Aria specific API

* PRO – Least work for facilities
* CON – More work for Aria writing Adapters
* CON – Polling only from Aria could be less efficient if want low latencies


 

### B – Aria Master, UAS slave, Aria specific API
* CON – Have to harmonise APIs across all facilities
* CON – More work for facilities
* PRO – Could/should be clearer what a facility would need to provide?
* CON – Less flexible as a new API to rule them all? Harder to expose facility specific quirks.

 

### C – P2P, non-Aria specific API
* CON – Need to get authentication working two ways
* CON – Harder to debug
* CON – lot of work for the facility
* PRO – Efficient low latency
* CON - No single system can now all problems


 

### D – P2P, Aria specific API

* CON – Need to get authentication working two ways
* CON – Harder to debug
* CON – Really lot of work for the facility
* PRO – Efficient low latency
* CON - No single system can report on what is stuck


## Linking (users, proposals?)
### A - Sync system(s) refuses and nags object owner to do needed work e.g. register in other system with orcid id
### B - Pull into staging area (which side(s)?) and resolve locally.