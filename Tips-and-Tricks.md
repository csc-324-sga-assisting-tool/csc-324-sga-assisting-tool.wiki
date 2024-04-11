Here's some tips when working on the project! These are learning that don't fit nicely anywhere but can be a resource if you're stuck!

## Bugs you might run into

### Front-end not updating after adding CSS

You might notice that adding new `CSS` properties to your React components and refreshing doesn't do anything. While it may be the case that your `CSS` didn't achieve what you wanted, another possible case is tree-shaking done by Tailwind CSS. Tailwind CSS will only include `CSS` properties used in our webapp in our final build. So, when you add a new property with `next dev` server running, your changes may not be visible because the `CSS` property  hasn't been picked by Next.js which will only recompile specific changed files. Thus, before trying a new approach, make sure to stop the `next dev` server, restart it and revisit your page to see if your changes worked!

### Next.js Caching - Data not updating

`Next.js` aggressively caches data so when there are changes in our database, we won't often see the updated data in our page. In our first demo, our deployed code wouldn't update the dashboard. To fix this issue, I added a `revalidatePath("/dashboard")` call in the function which adds a new budget. This tells `Next.js` to clear the cache for that path. 

For a more detailed guide on [`Next.js` caching](https://github.com/csc-324-sga-assisting-tool/csc-324-sga-assisting-tool)