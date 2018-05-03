Many objects in the game can have a 'proficiencies' container attribute.

They are all implemented differently.

In the Hero class you have:
1. hero.base_proficiencies -> this is a container of all proficiencies the hero _directly_ has. It doesn't include any attribute or item modifiers
2. hero.get_summed_proficiencies() -> a container of all combined proficiencies of the hero and it's related objects. This includes the attribute and item proficiencies.
3. hero.get_summed_proficiencies('foo') -> this return only the single summed Foo proficiency of the Hero and all it's relate objects (like items).
4. hero.proficiencies -> a cache of hero.get_summed_proficiencies(), only exists if you have called hero.get_summed_proficiencies() at least once. If hero.proficiencies exists calling hero.get_summed_proficiencies('foo') will update the value of Foo in the cache.

Item proficiencies are not the same as the Hero ones. They have there own implementation.

They look like:
1. item.proficiencies -> basically hero.base_proficiencies ... a container of all proficiencies of this specific item. These proficiencies can have custom Base values that are defined at item template creation time.

All other Proficiency implementation are (I believe) the same or similar to the Item style of proficiency. Though the custom Base value might not exist in other implementations?

For an additional testable set of examples check out [specifications/proficiencies_specification.ipynb](https://github.com/elthran/RPG-Game/blob/master/specifications/proficiencies_specification.ipynb) 

Ideally there should be only one style of implementation.
object.proficiencies -> which should return a lazy-loaded query of whatever attribute you want access to. 
The Hero object might still need hero.base_proficiencies that would refer to those attributes only on itself and not its dependants.