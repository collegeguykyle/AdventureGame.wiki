Q: Long term, how will map generation work? hand created as one texture like it is currently? procedural tiles kinda like the tile-based board games we've played for extra replayability?

A: My intent is to hand create a set number of base room backgrounds (like the grass portion of the room).  All other items in the room will be added as props (trees, tower, anything that a character could not walk over or change).  In this way new rooms could be easily created and altered and leaves the possibility for procedural generation open.  My current intent is to have certain rooms always encountered within a zone, while a "pool" of other rooms is created which are then randomly selected from.


Q: How will items/inventory work?  What level of interactivity/behaviour do you want items to have? Think about your most complex possible item.  Will each party member have their own inventory? Will items have an inventory (i.e. tree w/ hole in it)?  Again - think complexity.

A: No item will have a separate inventory (ie, no bags that hold more items etc).  Each character will have their own inventory and equipment.  Inventory will be handled in set number of slots, likely 9, with some of those blocked off so each characters has a different max inventory size.  Each character will have a different wearable equipment layout and will be able to equip only certain kinds of items.
-Currently debating having the currently equipped items determine the abilities the character has, ie use equipment as the progression system instead of leveling up.  So items will change characters stats, and change passive/active skills.
Certain items held in a characters inventory will change the results of room options.  Ie a character has rope in their inventory and tries to cross a river.  Their result is they get swept down stream, but since they have the rope in their inventory they instead save themselves.  Etc.


Q: What level of AI are you hoping for? I'm going to design/find a node-plugin so you can easily design behaviour trees I can then implement the actions for.

A: AI will only be needed for the battle portions.  I can't answer this question well yet based on my decision to change how I want combat to work.  But lower level AI will likely be effective. My thought is that each enemy unit will have certain actions they want to perform based on the battlefield conditions and will send up a priority for each potential action.  Then actions taken and in what order for the enemy units will be evaluated based on those priority submissions.


Q: Speaking of plugins, what other design capabilities are you looking for (like generic capabilities in the inspector, for instance )

A: The ability to design the results of room choices, dialog trees, events is what im shooting for. I'll need to draw this out to properly convey my thoughts on this topic I think.


Q: Multiplayer?

A: Not on initial release


Q: Latest thoughts on how map scrolling will work? I think it sounds neat to set up fixed positions (or boxes that contain valid positions) for the camera - this will allow the limited scrolling you mentioned
where necessary, but will also let us transition to your different "rooms" by simply moving the camera to another position box... Thoughts?

A: Would prefer to keep each room encounter to a distinct scene, however I think in some situations it would make sense to have rooms larger than a single camera view.  This would allow combat to feel less crowded when needed making movement actually matter, and possibly have certain events that open up additional parts of the room that were previously unseen, etc.  I think outside of battle the whole room either needs to be visible at once or should be designed in such a way that an arrow or something transitions the camera to another fixed view that the player can just switch between at will.  In combat if the room is larger than a camera view we def need to be able to scroll, or alternate approach would be to mouse wheel out to see the whole battlefield and wheel in to zoom back to a certain part.


Q: Will there be a minimap? Any map? If so, what should it look like?

A: Should be no need for a minimap.  The map will likely be handcrafted with fog of war on it that is removed as the player progresses and images inserted into set room slots to reflect what the player encountered along the way / the results of their choices.  A single large map of the game world that will never change and just show a dotted line of players path through it, and separate zone maps that are as described above.