Assuming you've `rc compile`'d your packages, you can interactively look at your ROOT files using xAOD objects via the following procedure

```python

import ROOT
ROOT.gROOT.Macro("$ROOTCOREDIR/scripts/load_packages.C")
ROOT.xAOD.Init().ignore()

filename = "input.root"
treename = "CollectionTree"

f = ROOT.TFile.Open(filename)
t = ROOT.xAOD.MakeTransientTree(f, treename)

for entry in xrange( t.GetEntries() ):
   t.GetEntry( entry )
   print( "Processing run #%i, event #%i" % ( t.EventInfo.runNumber(), t.EventInfo.eventNumber() ) )
   print( "Number of electrons: %i" % len( t.ElectronCollection ) )
   # loop over electron collection
   for el in t.ElectronCollection:
      print( "  Electron trackParticle eta = %g, phi = %g" %  ( el.trackParticle().eta(), el.trackParticle().phi() ) )
```