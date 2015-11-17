^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^
AttributeError: 'module' object has no attribute 'XYZBuilder'

Make sure everything in cfg file is spelled correctly.


^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^
    print 'No such builder configuration section: "bname"' % bname
TypeError: not all arguments converted during string formatting

Make sure all subbuilder names correspond to a subbuilder section.


^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^
AttributeError: 'XYZBuilder' object has no attribute 'abc'

Make sure you aren't using 'self.abc' for parameters defined inside of a function - their scope is only in the function!


^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^
ValueError: Instance "XYZ" of type Placement already in OrderedDict([(....MUCH OUTPUT........

You are creating a gegede schema object (shape/volume/position/rotation/placement) more than once with the exact same name. This might be happening if you have multiple configurations of the same builder, and have not included self.name, which will be *unique* for each configuration of the builder, in all of the object names. This could also be happening inside of a for loop making repeated placements, in which case you will want to add +str(index) into the name. Or perhaps you are naming the Position and Placement of a volume the same thing.


^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^
ValueError: too many values to unpack

Look in the rest of your output for a material definition. Are you defining a Molecule of only one element? This is a weird thing about python syntax: You need to put a comma after that one element in the elements=() list. For example:
   ArTarget = g.matter.Molecule("ArgonTarget", density="0.233*g/cc", elements=(("argon",1),))


^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^
IndexError: list index out of range

Look in the output above this error message. If you see a complaint about a get_volume('name') or get_builder('name') function, then the volume or builder name is not in the builder's ordered dictionary. This builder is not necessarily self, and if you are getting a volume, it is probably a builder that you got sometime earlier which lacks the volume name. Investigate this by printing the ordered dictionary in which you are looking for 'name':

print self.builders

or

print self.XYZBuilder.volumes

If you see get_volume('name') in the output, check that you've added the volume in XYZBuilder like so:

self.add_volume(namedvol_lv)

^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^~^
