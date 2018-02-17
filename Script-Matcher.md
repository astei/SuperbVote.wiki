SuperbVote includes a `script` matcher that will run an arbitrary JavaScript file of your choice as a matcher. SuperbVote uses the [Nashorn JavaScript engine](https://blogs.oracle.com/nashorn/) to run your matcher. This is excellent for adding functionality SuperbVote doesn't include out of the box, such as integrating your own custom vote matching functionality.

Note that your script will be run asynchronously, and it will not be safe to access resources normally accessed in the main thread. The Nashorn engine also has a non-trivial warmup time, so votes may be delayed as Nashorn initializes (there is no server lag as SuperbVote runs matchers asynchronously).

## Example matcher

### Service name is palindrome

```js
function matchVote(vote) {
    return palindrome(vote.serviceName);
}

function palindrome(word) {
    var cleaned = word.toLowerCase().replace(/[^a-z0-9]/g, "");
    return cleaned.split("").reverse().join("") == cleaned;
}
```

### Current player IP address is 127.0.0.1

**Note**: While this doesn't require `require-online: true`, it is highly recommended.

```js
function matchVote(vote) {
    var player = server.getPlayer(vote.uuid)
    if (player == null) return false
    return player.address.address.hostAddress === '127.0.0.1'
}
```

## JavaScript environment

You are in a bare-bones JavaScript support. Essentially, if it's bare ECMAScript 5, it'll work. (That means no DOM or Node.js bells and whistles, but see below for more detail.)

For convenience, the current Bukkit `Server` is exposed as the global `server`, and there is a helper method `callSync(fn)` that runs the specified `fn` in the main thread and returns its result.

Your best resources for working with this environment include the [Nashorn documentation](https://docs.oracle.com/javase/8/docs/technotes/guides/scripting/nashorn/), [Mozilla's comprehensive JavaScript documentation](https://developer.mozilla.org/en-US/docs/Web/JavaScript) and the [Spigot API reference](https://hub.spigotmc.org/javadocs/spigot/index.html?overview-summary.html).

## API

`function matchVote(vote)` - called when SuperbVote receives a vote.

## Vote object

The `vote` object passed to `matchVote` can be manipulated like a regular JavaScript object.

* `String name`
* `UUID uuid` - **Java object**
* `String serviceName`
* `Date received` - **Java object**
* `boolean fakeVote` - Indicates /sv fakevote use
* `String worldName`