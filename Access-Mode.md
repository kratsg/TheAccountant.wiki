We are entering a more advanced topic here. Because of this, there's not much documentation available about the technical details. Just a short summary on the EventLoop TWiki.

https://twiki.cern.ch/twiki/bin/viewauth/AtlasProtected/EventLoop#Access_the_Data_Through_xAOD_EDM

Although this could also do with a small update.

I would still not go into deep details here. Let me just say that in class access mode when you access an xAOD interface object/container named "Bla", xAOD::TEvent check if the input tree has a branch called "BlaAux.". If it has, then TEvent connects an object to that branch, and connects the interface object/container to this auxiliary object. While in branch access mode TEvent instead just creates a new xAOD::TAuxStore object, connects it to the input tree, and connects the interface object/container to this TAuxStore object.

When you call TEvent::copy(...) in class access mode, the code copies the interface and auxiliary objects into the output file. While in branch access mode the interface object is copied as-is, and the TAuxStore object is told that it should write all the auxiliary variables to the output file into separate branches. This last step produces no branch called "BlaAux.", just branches like "BlaAuxDyn.<varname>".

Now, when you try to read a file like this in class access mode, TEvent will look for a branch called "BlaAux.", but won't find any. So it will silently decide that apparently the interface object/container doesn't have/need an auxiliary store. So you get an exception about a missing auxiliary store when you ask something from the interface.

Notice that all of this is only interesting for stuff that you copied with TEvent::copy(...). When you create an interface and auxiliary container explicitly in memory and record those into the event, whatever mode the TEvent object is in, it will write these objects just like Athena does. (Compatible with class access mode.)

It works the other way around as well. Even if TEvent is in class access mode, you can force your newly created output objects to be in "branch format" by creating the auxiliary store of your interface with TEvent::recordAux(...).

https://svnweb.cern.ch/trac/atlasoff/browser/Control/xAODRootAccess/trunk/xAODRootAccess/TEvent.h#L163

This function call creates an xAOD::TAuxStore object behind the scenes, and gives you back a pointer to it. This can be useful when you want to be able to freely slim your output objects, independent of how you're accessing your input files. (But in the end this is almost entirely equivalent to using xAOD::AuxContainerBase/xAOD::AuxInfoBase as the auxiliary store of your object. Just a bit more efficient.)

Finally, about the exception: This I could tell mostly because I know the code. I know that SG::ExcNoAuxStore is thrown by interface objects/containers when you ask for an auxiliary variable from them, but they don't have an auxiliary store attached. So I knew that an xAOD::BTagging(Container) object must've thrown this exception.

When you try to de-reference an invalid ElementLink, you rather get one of these exceptions:

https://svnweb.cern.ch/trac/atlasoff/browser/Control/AthLinks/trunk/AthLinks/exceptions.h

In ROOT you just get a simple std::runtime_error...

https://svnweb.cern.ch/trac/atlasoff/browser/Control/AthLinks/devbranches/AthLinks-00-01-09-rootcore/AthLinks/ElementLink.icc#L382
