<h1>2025-03-26</h1>
<img src="https://github.com/user-attachments/assets/5dba56e7-0d02-4cee-847f-a1c97fe6f2ca">
<p>Did a bunch of bug fixing in this update. Turns out the NavMeshAgent.PathStatus was just not working for me. Possibly because it was checking the same frame that it was setting the destination. Regardless of reason, I ended up going with a distance check. This was my original idea and I had wanted to avoid it but here we are. If it becomes an issue I can test and consider going with the trigger collider plan or finding another.</p>
<p>There are still some bugs and missing features as to how this works. The villagers use exact positioning currently and if two villagers are going after the same resource then they can be stuck in an infinite dance. That can be fixed with stopping distance very easily. The issue I will run into, I think, is when each village starts having more than one villager and the village sends two villagers from the same village to the same resource.</p>
<p>My plan to get around that is to cache the surrounding resources and only refresh that every x seconds. This way each village can assign out resources(will need a null check if other villagers take the resource early) maybe like a queue where we can keep dequeueing until we have a non-null value or no values are left(aka trigger a refresh). This strategy will also require a cooldown so that it isn't constantly reading from the grid every frame while no resources exist.</p>

<h1>2025-03-25</h1>
<img src="https://github.com/user-attachments/assets/1aab5134-4e84-4ce6-b335-84a3f0104dab">
<p>This update was about working on the villager states and getting a working test up. There are some weird bugs where the villagers stopped going out after a while. It could be something to do with how the resources are assigned. I also want to maybe cache a listing. I'll have to reorganize how I handle that. But for now the system is working 80% of the time which is good enough. I may even want to revaluate the way the order of the states. Maybe the villagers should come back if the resource is collected by another villager.</p>

<h1>2025-03-17</h1>
<p>I'm actually writing this on the 20th as a cleanup and recap of everything that happened from the 14-17. During that time I was planning out the resource spawning and how each village would be able to find the resource close to them. I had a bunch of perliminary ideas, but I quickly gave into the demon of premature optimization. I wanted to come up with a better plan so I began researching spatial partitioning and grid systems. I thought I had dabbled in tables before but this was a much cooler way of working with it.</p>
<p>Now my system utilizes a massive grid where objects of multiple types can live inside. This allows us to traverse the map sort of like a massive Assassins Creed map, which is essentially what I did but with rigid borders. So this simplifies each village finding resources in their current block or any other adjacent block.</p>
<img src="https://github.com/user-attachments/assets/721b7c25-ffd7-45f3-9850-3365b338457f">
<p>I included OnDraw gizmos for easy viewing. We can see the grid respond to knowing that objects are spawning in it's area and we can see the village in the center's radius of search.</p>

<h1>2025-03-16</h1>
<p>Today is all about resources and getting a little test going of the spatial partitioning.</p>
<p>After a bunch of work setting up the spatial partitioning I got everything working well enough.</p>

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