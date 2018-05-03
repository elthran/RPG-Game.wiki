Many objects in the game can have a 'proficiencies' container attribute.

They are all implemented differently.

In the Hero class you have:
1. hero.base_proficiencies -> this is a container of all proficiencies the hero _directly_ has. It doesn't include any attribute or item modifiers
2. hero.get_summed_proficiencies -> a container of all combined proficiencies of the hero and it's related objects. This includes the attribute and item proficiencies.
3. hero.get_summed_proficiencies('foo') -> this return only the single summed Foo proficiency of the Hero and all it's relate objects (like items).
4. hero.proficiencies -> a cache of hero.get_summed_proficiencies ... that has never been tested and probably doesn't query correctly.


Item proficiencies are not the same as the Hero ones. They have there own implementation.