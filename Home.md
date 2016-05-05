If you're looking to install Analytics.js through Segment, visit the [Analytics.js Quickstart][].

If you'd like to use Analytics.js outside of Segment but don't need to customize your build, pre-built [unminified][] or [minified][] versions of analytics.js found in the [root of this repository][analytics.js].

Once you've done that, you'll want to mimic the Segment snippet by stubbing out the methods on the `window` and downloading your built version of the script asynchronously. For an example of doing that and initializing your integrations with options, [see here](https://gist.github.com/cyberwombat/11008970). (Thanks @cyberwombat!)

If you're looking to produce a custom build of Analytics.js, see [Building a Custom Distribution](Building-a-Custom-Distribution).


[analytics.js]: https://github.com/segmentio/analytics.js
[unminified]: https://github.com/segmentio/analytics.js/blob/master/analytics.js
[minified]: https://github.com/segmentio/analytics.js/blob/master/analytics.min.js
[analytics.js quickstart]: https://segment.com/docs/libraries/analytics.js/quickstart/