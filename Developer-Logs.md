<h1>2025-03-16</h1>
<p>Today is all about resources and getting a little test going of the spatial partitioning.</p>

<h1>2025-03-15</h1>
<p>Thought more over how to handle the resource generation amongst multiple villages. I looked into spatial partitioning and think going with a simple grid simple would probably just be best. So I'm going to change the plan from having the resources spawned randomly to have a grid system like the swipe blocks puzzle algorithm.</p>

<h1>2025-03-14</h1>
<p>Did some work on setting up all the classes but decided I need to map out my plan a little more before going straight for it.</p>
<p>The approach I want to go for is a manual dependency injection with deferred initialization strategy. So each class will register themselves, if required, in Awake() and then will pull dependencies in Start(). The singleton GameManager will handle the manual/global DI approach.</p>

<h1>2025-03-10</h1>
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