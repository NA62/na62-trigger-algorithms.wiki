# na62-trigger-algorithms
Welcome to the Wiki of the L1/L2 trigger algorithms library of the NA62 PC-farm.

## Getting the code
If you want to contribute to the code please see the wiki page [[GettingStarted]] to get access to the code.

## Understanding the framework
The dataflow and code structure is explained in the wiki page [[Structure]].

## Configuration
 * [[TriggerBypassing]]
 * [[Downscaling]]
 * [[Flagging Mode]]

## L1 Trigger Algorithms
All L1 trigger algorithms have been tested on 2014 data (to see details click [here](https://indico.cern.ch/event/400821/#preview:1100417)).

The following trigger algorithms (except for LAV) have been implemented and deployed within the NA62 PC-farm framework during 2015 NA62 run:
 * [[KTAG sector multiplicity]]
 * [[CHOD hit multiplicity]]
 * [[RICH hit multiplicity]]
 * [[RICH hit spread]]
 * [[LAV hit multiplicity]]

See: 
* Run 2712 (Bursts 0-66 only) on 30-07-2015 for KTAG-CHOD-RICH L1 trigger algorithms executed in cutting mode. 
Trigger decoding can be found in [[L1 trigger word]]. 
* Run Number 2714 on 30-07-2015 for KTAG L1 trigger algorithm executed in [[Flagging mode]].