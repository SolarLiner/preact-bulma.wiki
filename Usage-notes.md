# Usage notes

Found here are a collection of tips on using the library.

## Where is the `Column` component?

Columns in bulma are highly customizable, such as per-breakpoint sizes, offsets, variable gap-width, etc. Encapsulating this in a component would either make a component full of attributes and hard to maintain. Another solution would be to have several components, which would greatly increase the size of the package. At 3kB, `preact-bulma` is fat enough as it is.