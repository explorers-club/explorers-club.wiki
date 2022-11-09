Welcome to the explorers-club wiki!

Here we will capture best practices, development notes, and learnings as we go.

## Container vs Components

Why name a component `.component.tsx` file versus `.container.tsx`? Use `.component.tsx` if the component is purely visual or if it is intended to be re-used (even if it contains coupled business logic). Use `.container.tsx` if the component will likely never be re-used and we only need once instance of it.