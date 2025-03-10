<h1>Dev Logs</h1>

<h2>2025-03-10</h2>
<p>So today was just about getting this idea down on paper.</p>
<p>I'm thinking of having the Villagers use the state pattern with the facade pattern to just make it smoother. But I was thinking about these states</p>
<ul>
<li>WaitForTask</li>
<li>GoToResource</li>
<li>GetResource</li>
<li>ReturnToVillage</li>
<li>EmptyInventory</li>
</ul>

<p>Then I'll use a behavior tree in the VillageController to set the states. I'm also thinking of pulling the resource reference from the Village. That way the Village is the brain and two Villagers won't go to the same resource. Maybe the Village will just always know of all the resources or they will constantly do a search. I'll have to think about how to best handle that but I'm sure that whatever I do will be fine performance-wise.</p>

<p>I also want to use the decorator pattern on the VillageController to have the villages evolve "randomly" but I can then control the buffs and debuffs. But I'll think about that later. For now I just want to focus on the VillagerController and states. I'll just make a test script to stand in for the village until I build that.
</p>