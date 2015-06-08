# MC14 (Rel. 19)

The datasets can be found [here](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/AtlasProductionGroupMC14a#DC14_Datasets) for MC14. The ptag definitions can be found [here](https://twiki.cern.ch/twiki/bin/view/AtlasProtected/DerivationProductionTeam#Info_on_AtlasDerivation_caches_a).

The following can be found on `tier3` at `/share/t3data3/kratsg/xAODs`. Only one root file per sample is included (usually the `AOD.*._000001.pool.root.*` file) to conserve on space for local testing.

## Signal

### Gluino to off-shell stops (Gtt)

```
mc14_13TeV:mc14_13TeV.######.Herwigpp_UEEE4_CTEQ6L1_Gtt_G*_T*_L*.merge.AOD.e3094_s1982_s2008_r5787_r5853/
```
  :question:  | ###### | Gluino Mass | Top Mass | Lepton Mass | Comments 
:------------:|:------:|:-----------:|:--------:|:-----------:|----------
:white_circle:| 204533 | 1000 | 5000 | 100 | 
:white_circle:| 204534 | 1300 | 5000 | 100 | 
:white_circle:| 204535 | 1600 | 5000 | 100 | 
:white_circle:| 204536 | 1900 | 5000 | 100 | 
:white_circle:| 204537 | 2200 | 5000 | 100 | 
 :red_circle: | 204538 | 2500 | 5000 | 100 | has zero files
:white_circle:| 204539 | 1300 | 5000 | 400 | 
:white_circle:| 204540 | 1300 | 5000 | 700 | 
:white_circle:| 204541 | 1300 | 5000 | 900 | 

```
mc14_13TeV:mc14_13TeV.204533.Herwigpp_UEEE4_CTEQ6L1_Gtt_G1000_T5000_L100.merge.AOD.e3094_s1982_s2008_r5787_r5853/
mc14_13TeV:mc14_13TeV.204534.Herwigpp_UEEE4_CTEQ6L1_Gtt_G1300_T5000_L100.merge.AOD.e3094_s1982_s2008_r5787_r5853/
mc14_13TeV:mc14_13TeV.204535.Herwigpp_UEEE4_CTEQ6L1_Gtt_G1600_T5000_L100.merge.AOD.e3094_s1982_s2008_r5787_r5853/
mc14_13TeV:mc14_13TeV.204536.Herwigpp_UEEE4_CTEQ6L1_Gtt_G1900_T5000_L100.merge.AOD.e3094_s1982_s2008_r5787_r5853/
mc14_13TeV:mc14_13TeV.204537.Herwigpp_UEEE4_CTEQ6L1_Gtt_G2200_T5000_L100.merge.AOD.e3094_s1982_s2008_r5787_r5853/
mc14_13TeV:mc14_13TeV.204538.Herwigpp_UEEE4_CTEQ6L1_Gtt_G2500_T5000_L100.merge.AOD.e3094_s1982_s2008_r5787_r5853/
mc14_13TeV:mc14_13TeV.204539.Herwigpp_UEEE4_CTEQ6L1_Gtt_G1300_T5000_L400.merge.AOD.e3094_s1982_s2008_r5787_r5853/
mc14_13TeV:mc14_13TeV.204540.Herwigpp_UEEE4_CTEQ6L1_Gtt_G1300_T5000_L700.merge.AOD.e3094_s1982_s2008_r5787_r5853/
mc14_13TeV:mc14_13TeV.204541.Herwigpp_UEEE4_CTEQ6L1_Gtt_G1300_T5000_L900.merge.AOD.e3094_s1982_s2008_r5787_r5853/
```
## Background
### all hadronic

We're going to use the derived xAODs here. In particular, I believe the ones we care about are `JETM6` and `JETM8`. The only(?) data sample that fits what we want is

```
mc14_13TeV:mc14_13TeV.110351.PowhegPythia_P2012_ttbar_allhad.merge.DAOD_JETM8.e3232_s1982_s2008_r5787_r5853_p1862/
```

According to the [JetMET Derivations twiki](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/JsvProduction), as well as samples available using `dq2-ls` -- the above is the only one I can find that fits the bill.

#### Other possible samples

```
mc14_13TeV:mc14_13TeV.184177.PowhegPythia_P2012_ttbar_allhad_mtt_1100_1300.merge.DAOD_JETM8.e3232_s1982_s2008_r5787_r5853_p1862/
mc14_13TeV:mc14_13TeV.184178.PowhegPythia_P2012_ttbar_allhad_mtt_1300_1500.merge.DAOD_JETM8.e3232_s1982_s2008_r5787_r5853_p1862/
mc14_13TeV:mc14_13TeV.184179.PowhegPythia_P2012_ttbar_allhad_mtt_1500_1700.merge.DAOD_JETM8.e3232_s1982_s2008_r5787_r5853_p1862/
mc14_13TeV:mc14_13TeV.184180.PowhegPythia_P2012_ttbar_allhad_mtt_1700_2000.merge.DAOD_JETM8.e3232_s1982_s2008_r5787_r5853_p1862/
mc14_13TeV:mc14_13TeV.184181.PowhegPythia_P2012_ttbar_allhad_mtt_2000p.merge.DAOD_JETM8.e3232_s1982_s2008_r5787_r5853_p1862/
```

### non-all hadronic

We're going to use the derived xAODs here. In particular, I believe the one we care about is `SUSY4`

```
mc14_13TeV:mc14_13TeV.110401.PowhegPythia_P2012_ttbar_nonallhad.merge.DAOD_SUSY4.e2928_s1982_s2008_r5787_r5853_p1862/
```

According to the [SUSY xAOD Derivations twiki](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/SUSYxAODDerivations#Available_SUSY_DxAODs_cache_19_1), 

> 13 TeV skimmed MC: mc14 13TeV%DAOD SUSY%p1862% 

> 13 TeV unskimmed MC: mc14 13TeV%DAOD SUSY%p1863% (SUSY1) 

which means, given that I know the sample DID is `110401` with AMI tag `r5853` and [panda job](http://panda.cern.ch/server/pandamon/query?mode=taskquery&qTaskName=mc14%25110401%25&qProjectMode=atlas&qTASEARCH=TASK&qMore=status+!%3D+%27aborted%27&qsubmit=QuerySubmit), we're probably using the `p1862` one.

#### Other possible samples

```
mc14_13TeV:mc14_13TeV.184172.PowhegPythia_P2012_ttbar_nonallhad_mtt_1100_1300.merge.DAOD_JETM6.e3232_s1982_s2008_r5787_r5853_p1862/
mc14_13TeV:mc14_13TeV.184173.PowhegPythia_P2012_ttbar_nonallhad_mtt_1300_1500.merge.DAOD_JETM6.e3232_s1982_s2008_r5787_r5853_p1862/
mc14_13TeV:mc14_13TeV.184174.PowhegPythia_P2012_ttbar_nonallhad_mtt_1500_1700.merge.DAOD_JETM6.e3232_s1982_s2008_r5787_r5853_p1862/
mc14_13TeV:mc14_13TeV.184175.PowhegPythia_P2012_ttbar_nonallhad_mtt_1700_2000.merge.DAOD_JETM6.e3232_s1982_s2008_r5787_r5853_p1862/
mc14_13TeV:mc14_13TeV.184176.PowhegPythia_P2012_ttbar_nonallhad_mtt_2000p.merge.DAOD_JETM6.e3232_s1982_s2008_r5787_r5853_p1862/
```

# MC15

# DC15

Look at the following pages

- https://twiki.cern.ch/twiki/bin/view/Atlas/SpecialRunsIn2015
- https://atlas.web.cern.ch/Atlas/GROUPS/DATAPREPARATION/DataSummary/2015/

and we hope this page will eventually be updated
- https://twiki.cern.ch/twiki/bin/view/AtlasProtected/DataMCForAnalysis