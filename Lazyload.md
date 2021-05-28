# Context

UI continue to grow. every component added to it is added everywhere.
Lazyload means we would like the app to download only needed code.

# Option 1: Lazyload per route



# Option 2: Lazyload per component

This is the React.Lazy + import() function.

* ui-scripts support dynamic import [#39](https://github.com/Talend/ui-scripts/pull/39)

An other option to do so is to rely on UMD. Example POC [lazyload react ace in forms #3258](https://github.com/Talend/ui/pull/3258)