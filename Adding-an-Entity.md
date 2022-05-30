In the implementation (Section 4) of the paper, we discuss two classes of mutation, Changing Object Color (Section 4.2) and Adding Entities (Section 4.3). This page discusses additional algorithmic details for the implementation of the Adding an Entity mutation. 

# Algorithm
The main algorithm is implemented in `image_mutator.py` in the function `add_instance(semantic_label, bg_id, add_id, rotation)`, [available here](https://github.com/less-lab-uva/perception_fuzzing/blob/79bebf8d4c98cc6d597a21a0abdddab2074ffe3a/src/images/image_mutator.py#L583).

## Parameters
The function parameters are:
* `semantic_label` - a `string` indicating the semantic label of the entity to add. This must be a class recognized by the underlying dataset. The default value is `car` as used for the 'Add Car' mutation, but `person` is also explored for the 'Add Pedestrian' mutation.
* `bg_id` - the unique identifier of the background image to add the entity to (the destination image). This identifier corresponds to the identifier used in the underlying dataset. This parameter defaults to `None`, in which case the algorithm will select a destination image at random. Specifying this parameter is mainly used to reproduce a previously performed mutation.
* `add_id` - the unique identifier of the entity to add. This identifier corresponds to the identifier used in the underlying dataset. This parameter defaults to `None`, in which case the algorithm will select an entity semi-randomly while ensuring conformity. Specifying this parameter is mainly used to reproduce a previously performed mutation. 
* `rotation` - Unused in the study, this parameter was briefly explored as an option to expand the space of available mutations by allowing added entities to be rotated from their original position. Defaults to `None`, if specified, gives the amount to rotate the entity before adding, in radians.

