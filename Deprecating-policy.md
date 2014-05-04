Each deprecation in the code should have an issue associated with it. This serves two purposes:

1. So that we remember to eventually remove the deprecated behavior.
2. To give people more information why the feature is deprecated.

Use this issue number in the `@deprecated` decorator.

**How long should deprecations last?**

As per @asmeurer : 
> I'd say no longer than a year, as long as a release has been made (so that people actually see the deprecation), and it can be less if the removal of the feature is preventing other things from being implemented (considerations for how heavily used the feature is and how easy it is to transition to something else are important too).

**Release note entry**

The deprecation should be added to the release notes for the upcoming release