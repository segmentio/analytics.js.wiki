Version `1.0.0` of analytics.js introduces a new model for tracking pageviews that was lacking from earlier versions. We used to assume that `initialize` meant a pageview had occurred, which works for some integrations, but not for others, and generally led to a bunch of edge cases being very hard to account for.

In `1.0.0` we've added a new method called `page` that separates the idea of initialization from the actual tracking of pageloads. This means that it will be significantly easier for single page apps to track their pageviews with analytics.js. And folks who wanted to track additional properties on pageviews will benefit too.

If you want to see how the new page API came to be, checkout [this issue's discussion](https://github.com/segmentio/analytics.js/issues/153).


### A New Initialization Process.

In older versions of analytics.js you'd initialize by doing this:

```js
analytics.initialize({
  'Google Analytics': 'UA-XXXXXXX-X'
});
```

And that would kick off an initial pageview. Instead, in `1.0.0` you initialize like this:

```js
analytics.initialize({
  'Google Analytics': { tracking: 'UA-XXXXXXX-X' }
});
analytics.page();
```

_Note: we no longer use the shortened `key` syntax, since too many integrations didn't have support it so it started becoming a nuisance

That way all of the providers that assume a pageview event has fired when they first load can load when you call `page`. We're no longer assuming that `initialize` also means `page` like we were before, so lots of existing issues can be resolved easily. For example, if you want to add a `name` or `properties` to the initial pageview, that's trivial:

```js
analytics.initialize({ /* settings... */ });
analytics.page('Signup', { path: '/signup' });
```

And then as usual we will take that `name` and those `properties` and convert them for each integration into the best way the integration knows how to track them. For example, in Mixpanel that will automatically track a `Viewed Signup Page` event so that you can use those page events in your funnels.

That means you can also separate that `page` call out into your single-page apps individual page codebases without having to keep all of that logic in your top-level header template.


### New and Changed Options.

To go along with the new page API, some of the integration options have been changed. Here's a list of them:

* Amplitude
  * rename `pageview` option to `trackAllPages`
  * add `trackNamedPages` option
* Google Analytics
  * add `trackNamedPages` option
  * remove `initialPageview` option
* Keen IO
  * rename `pageview` option to `trackAllPages`
  * add `trackNamedPages` option
  * remove `initialPageview` option
* Lytics
  * remove `initialPageview` option
* Mixpanel
  * rename `pageview` option to `trackAllPages`
  * add `trackNamedPages` option
  * remove `initialPageview` option
* Olark
  * rename `pageview` option  to `page`
* Tapstream
  * remove `initialPageview` option
  * add `trackAllPages` option
  * add `trackNamedPages` option
* Trak.io
  * remove `pageview` option
  * remove `initialPageview` option
  * add `trackNamedPages` option
* Woopra
  * remove `initialPageview` option

Generally if you were using the `pageview` option, that will now map to `trackAllPages`. And then we've added new options for `trackNamedPages` that will give you the nice `Viewed {{ page }} Page` events. And we've been able to remove all of the `initialPageview` options with the new initialization logic, cleaning up lots of the code.


### Other new things.

Version `1.0.0` also introduces a couple new features. The biggest is that we've added the always-handy `use` method to the core analytics object, making adding plugin super easy. Because of that, we were able to separate the integration logic out into two new repositories to keep code complexity down: [`analytics.js-integration`](https://github.com/segmentio/analytics.js-integration) and [`analytics.js-integrations`](https://github.com/segmentio/analytics.js-integrations).

We also now:

* check to see if the integration has already been loaded, so we don't load it twice.
* debug all of our code method calls and integration method calls.
* have an event emitter mixed into the core `analytics` object and emit on all methods.



