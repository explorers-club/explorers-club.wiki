# Atomic Components

![image](https://user-images.githubusercontent.com/718391/219144059-6dd01d41-db22-4cfe-9736-98c18c0f6184.png)d

Follow Atomic Design per https://bradfrost.com/blog/post/atomic-web-design/

## Atoms

- Generally don't have state of their own.

## Molecules

- Generally have some simple state.
- Should be simple to mock data.

## Organisms

- Generally use Xstate machines for organizing state and transitions.
- Might be harder to mock data for directly, can mock using injected stores from context.

## Screens

- Responsible for the layout and structure, but majority of content logic is imported from organisms.

# File Extensions

## ____.component.tsx

Used for react components.

## _____.container.tsx

Used for container "smart" components that handle the business logic when coupled with a "dumb" presentational component.

Container components is generally the place where xstate machines are set up, configured, and passed down to children either through context + hooks or props.

## _____.stories.tsx

Storybook files typically coupled with a component.

## _____.machine.tsx

Xstate configs for machines.

## _____.selectors.ts

Constains selectors for pulling and transform data from state stores.

## _____.constants.ts

Constant files should generally not import from other files.

## _____.types.ts

Typically exports zod schemas and TS types.