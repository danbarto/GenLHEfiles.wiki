How to do validation of MCM requests with split-up jobs:

Clone this repository:
```
git clone https://github.com/danbarto/GenLHEfiles.git
```

Make sure you have a valid proxy, then go to
```
cd GridpackWorkflow/test/scripts
```
Get your fragment with e.g. (example shown for SUS-RunIIFall17wmLHEGS-00012)
```
curl -s --insecure https://cms-pdmv.cern.ch/mcm/public/restapi/requests/get_fragment/SUS-RunIIFall17wmLHEGS-00012 --retry 2 --create-dirs -o fragments/SUS-RunIIFall17wmLHEGS-00012-fragment.py
```
Submit your jobs to condor using (again example for SUS-RunIIFall17wmLHEGS-00012).
```
python submitLHEPythiaCondorJob.py TTZJetsToQQ_5f_NLO --in-file=/hadoop/cms/store/user/dspitzba/Gridpacks/TTZJetsToQQ_5f_NLO_tarball.tar.xz --fragment=fragments/SUS-RunIIFall17wmLHEGS-00012-fragment.py --nevents=50 --njobs=3
```
For 25000 events splitting up into 25-50 jobs with 500-1000 events each should work.

To get the results, do
```
python harvestResults.py --logDir logs/TTZJetsToQQ_5f_NLO   
```