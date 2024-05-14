Front-end components are elements of the user interface that the user sees and interacts with, they include navigation menus, sidebar, forms, buttons, and many more. We use [https://flowbite-react.com/docs/components/accordion](https://flowbite-react.com/docs/components/accordion) to get simple already structured components that we can easily edit to fit our standards.

# Some Editing Tips For Components

## Our Special Color Palette
In each component, we see different places where colors are included such as background colors(bg-black, bg-white) or text colors(text-gray, text-black). If we want to use our color palette which we had decided on at the start of the project, these colors have been included in the code base in the `csc-324-sga-assisting-tool/tailwind.config.ts` file going from the lightest colors as palette-1 to the darkest one as palette-5. Hence, you can use these colors by changing `bg-white` to `bg-palette-2`.

## When not familiar with CSS spacing, sizing, or alignment 
You can use [https://tailwindcss.com/docs/margin](https://tailwindcss.com/docs/margin) to search for specific CSS commands that are included in the components to change the size or justification. For example, in components, we see the `mr-3` in the className we can go to the tailwinds docs and search for `mr-3` to see that it refers to the margin specifically `margin-right: 0.75rem; /* 12px */`.

## When the Components Need to be Server vs Client side
In the flowbite-react components link, we see that some components have client.tsx and server.tsx, and some only have client.tsx. We should always aim to use the server.tsx when available, this means our front-end renders on the server side and can call our back-end functions. However, some components only have client.tsx, these are rendered on the client side meaning that they are used with react hooks such as `useState` or for browser interactions such as `on-click` events. Client-side components can not call back-end functions. If your component needs to interact with the back but is only client-side components, you can create a server-side function file that includes `'use server';` at the top of the file to call the back-end function and then export that function to be called in the client-side function file. Remember all client-side function files has `use client;` at the top of the file too.

## Server Side Action
- An important consideration when making a component client side is to also consider how they're gonna send data back to the server (especially since most client side components are gonna interactive forms or stateful elements). We do so by using [server actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)

A server action is a backend function that the client side can call; however to make this possible it has some limitations most notably:
  - a server action can't have a class / interface as a parameter
thus we have to be careful about how pass our Data Model from server to client components. The current approach is for the server action itself to load the default model, thus avoiding the boundary crossing. When we need to test, we use flags to set the Data / Auth model directly and pass it to the client since we don't need to worry about this boundary during testing (the server / client boundary only exists once we deploy our code)

 