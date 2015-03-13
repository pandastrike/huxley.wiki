# Huxley Mixins

Mixins are templatized [[launch descriptions]] that can be loaded from a repository. The templates can be instantiated and copied into the current repository using the `mixin add` command.

The Huxley core team will provide an initial set of mixins that fit our scenarios. Our hope is that the developer community will use these as examples and add mixins for their own scenarios. For example, we often run Node Web servers, so we will provide a mixin that “knows” how to do that. But we probably wouldn't provide a Rails mixin because we don't do much Rails work these days and there are other people in the developer community would have a better idea of what would be most useful in a Rails mixin.

## Initial List of Mixins

Since it's not entirely clear what the initial set of mixins should be, nor how they should work, this section will list the mixins that the core team is already committed to building.

- [Node][35] / [HA][48]
- Elasticsearch
- Kibana
- Redis

[35]:https://github.com/pandastrike/huxley/issues/35
[48]:https://github.com/pandastrike/huxley/issues/48
