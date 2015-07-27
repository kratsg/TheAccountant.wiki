The [internal note](https://cds.cern.ch/record/2011623) contains all the work that we're working on.

* IProcess the benchmark samples:
  * tt Powheg+Pythia 110401 (filtered samples 184172-184176 not used) 
  * tt+EW : Madgraph+Phythia 119355+174832+174833+119353+174830+119583 
  * Gbb & Gtt
* Implement the standard preselection
  * 4 jets with pT>30GeV
  * 2 b-jets with pT>30GeV
* Make some kinematic and object distributions
  * number and pT of jets
  * number and pT of b-jets
  * number and pT of w-tags
  * number and pT of top tags
  * Meff distribution
  * MET distribution
  * MET delta-phi selection
  * lepton pT and isolations (for veto in the case of the 0-lepton analysis)
* Comparison of 25ns samples and 50ns signal samples (probably less important)
* Comparison of EM+JES calibration and LCW+JES calibration (probably less important, go with LC+JES for walkthrough, but will have to switch to EM+JES for CONF)
* Comparison of different METs (Track vs RefFinal)

https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/JetEtmissRecommendationsMC15
https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/DerivationFramework/DerivationFrameworkSUSY/trunk/share/SUSY10.py