This page will detail all of the configuration runs being done.

- **name** gives a name for the job run and clicking it will link you to the configurations for the job that is specified.
  - See [this gist](https://gist.github.com/kratsg/9832470d5efe73b8b4a7) for all configurations run. For information about the MultiBJet information, see [SusyMultibjetAnalysis#Samples](https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/SusyMultibjetAnalysis#Samples)
- **type** will often specify both data and mc.
  - Sometimes there are extenuating circumstances where only data is run over or only MC is run over, for a given MBJ run - in that case, plots are made using a combination of both TA runs (data + mc)
- **output** is the location of the output of the TA run within [faxbox/kratsg/TA/outputs](http://faxbox.usatlas.org/user/kratsg/TheAccountant/outputs).
  - These will usually be the histograms and/or optimization ntuples, as well as the `CookTheBooks.log`.
- **plots** is the location of the plots of the TA run within [faxbox/kratsg/TA/plots](http://faxbox.usatlas.org/user/kratsg/TheAccountant/plots).
  - Plots will usually have the format of `TAXX_MBJYY` or `TAXX_MBJYY.MBJZZ` where `MBJYY`, `MBJZZ` correspond to outputs from Multibjets. If there are multiple runs, the data is usually collected. Every plot made will have a `config_xyz.yml` file associated with it to make it easy to reproduce it exactly in the future, located in [kratsg/TakeOverTheWorld](https://github.com/kratsg/TakeOverTheWorld)
- **comments** will specify major comments about a particular run if needed.
  - Examples include mentioning only a change from standard preselections (see `TA01`) or referencing another run with a `+` change (like a merge or override).

---

Initial standard preselection:

- 4 jets with pT > 30 GeV
  - 2 b-jets with pT > 30 GeV
    - loose working point, MV2c20
- dPhiMin(jet, MET) > 0.4
- MET > 50 GeV
- Exactly 0 leptons (lepton veto)

name | type | outputs | plots | comments
-----|------|--------|-------|----------
[TA01](https://gist.github.com/kratsg/9832470d5efe73b8b4a7#file-ta01) | data | [TA01_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/outputs/TA01_MBJ17-18-19) | [TA01_MBJ17-18-19.MBJ19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/plots/TA01_MBJ17-18-19.MBJ19) | standard preselections
[TA01](https://gist.github.com/kratsg/9832470d5efe73b8b4a7#file-ta01) | mc | [TA01_MB19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/outputs/TA01_MB19) | see data | standard preselections
[TA02](https://gist.github.com/kratsg/9832470d5efe73b8b4a7#file-ta02) | data, mc | [TA02_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/outputs/TA02_MBJ17-18-19) | [TA02_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/plots/TA02_MBJ17-18-19) | pT jet > 100 GeV
[TA03](https://gist.github.com/kratsg/9832470d5efe73b8b4a7#file-ta03) | data, mc | [TA03_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/outputs/TA03_MBJ17-18-19) | [TA03_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/plots/TA03_MBJ17-18-19) | >= 1 fat jet with pT >= 300 GeV
[TA04](https://gist.github.com/kratsg/9832470d5efe73b8b4a7#file-ta04) | data, mc | [TA04_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/outputs/TA04_MBJ17-18-19) | [TA04_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/plots/TA04_MBJ17-18-19) | TA03 + substructure plots enabled
[TA05](https://gist.github.com/kratsg/9832470d5efe73b8b4a7#file-ta05) | data, mc | [TA05_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/outputs/TA05_MBJ17-18-19) | [TA05_MBJ17-18-19](http://faxbox.usatlas.org/user/kratsg/TheAccountant/plots/TA05_MBJ17-18-19) | TA04-modified for [#72](https://github.com/kratsg/TheAccountant/issues/72)

---

For more information about where you might find input AODs that go into the MBJ framework, look at the following pages

- https://twiki.cern.ch/twiki/bin/view/Atlas/SpecialRunsIn2015
- https://atlas.web.cern.ch/Atlas/GROUPS/DATAPREPARATION/DataSummary/2015/

and we hope this page will eventually be updated

- https://twiki.cern.ch/twiki/bin/view/AtlasProtected/DataMCForAnalysis