```c++
    const xAOD::TruthParticleContainer* truth_particles(nullptr);
    RETURN_CHECK("ClassifyEvent::execute()", HF::retrieve(truth_particles, "TruthParticle", m_event, m_store, true), "");
    Info("execute()", "Details about the truth particles... +/-[5, 6, 24, 32, 33, 34]");
    for(const auto truth_particle: *truth_particles){
      bool hasSelfChild = false;
      for(unsigned int it = 0; it < truth_particle->nChildren(); ++it){
        if( truth_particle->child(it)->pdgId() == truth_particle->pdgId() ){
          //Info("execute()", "\t\tIt contains itself. Skipping it.");
          hasSelfChild = true;
          break;
        }   
      }   
      if(hasSelfChild) continue;
      Info("execute()", "\t\tpT: %0.2f GeV\tm: %0.2f GeV\teta: %0.2f\tphi: %0.2f", truth_particle->pt()/1000., truth_particle->m()/1000., truth_particle->eta(), truth_particle->phi());
    }   
  }
```


```c++
  if(eventInfo->eventNumber() == 99){
    for(auto jet: *in_jets){
      std::cout << "\tpt: " << jet->pt() << "\tm: " << jet->m() << "\teta: " << jet->eta() << "\tphi: " << jet->phi() << "\tNum Constit: " << jet->numConstituents() << std::endl;
      std::vector< ElementLink< xAOD::IParticleContainer > > truthParticleLinks;
      if(jet->getAttribute("Truth", truthParticleLinks)){
        for(auto truthParticleLink: truthParticleLinks){
          if(truthParticleLink.isValid()){
            auto truth = *truthParticleLink;
            std::cout << "\t\tpt: " << truth->pt() << "\tm: " << truth->m() << "\teta: " << truth->eta() << "\tphi: " << truth->phi() << std::endl;
          }   
        }   
      }   
    }   
```