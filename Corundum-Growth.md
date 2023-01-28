The speed and size of growth correlate with how deep the corundum is.

Before we continue, it's important to state that the depth is ALWAYS added by 64 to ensure that it doesn't break the math, for consistency, it'll be referred to as newDepth so there isn't any confusion.

On a random tick (the ticks that grow the corundum), it has a 3/newDepth chance of actually ticking, any newDepth below 3 is just considered certain, and therefore guaranteed to be a tick.

Now that the speed's done, let's get to the size, the size is decided by (384 - newDepth) / 96. This means that at y = -64, the size is 4. The size is defined by how many corundums are in a row that the code can scan for. It does this in a random order of directions ONCE. This means that it makes the growth in multiple directions to be even more random.

Now! The way it actually grows. There is a 1/4 chance of every GUARANTEED TICK that it'll grow. Else a cluster will grow instead. If the corundum grows instead of the cluster, there is a chance of 3 clusters spawning on that new corundum going by values of 1/2, 1/4 & 1/8. But they can be randomly on any blockface of that new corundum, so if they overlap, then it could actually change the chances of the 3 clusters qued to spawn. If we account for the direction overlap, their chances now look like this (Remember that there are 8 directions): 1/2, 1/4 - 1/(4 * 8), 1/8 - 2/(8 * 8).

That's the internals on corundum growth. For more information, I highly advise you to look at the code.