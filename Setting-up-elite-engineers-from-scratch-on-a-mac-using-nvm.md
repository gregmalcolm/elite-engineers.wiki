For this installation test I started with a fresh clone of elite-engineers

First, confirming I have nvm installed and I'm using node 4.4.5:
```
$ nvm use 4.4.5
Now using node v4.4.5
$ nvm ls

v0.10.24
v0.12.2
v0.12.4
v0.12.7
v4.0.0
v4.4.5
v6.2.1
current: 	v4.4.5
default -> 4.4.5 (-> v4.4.5)
$ npm -v                    <-- I _think_ it's ok if this is the v2+
3.9.5
$ node -v                   <-- This part is essentional
v4.4.5
```

The setup is clean, but just to confirm:

```
$ rm -rf node_modules tmp   <-- I just cloned, but if I wanted to be sure I'm starting from scratch
$ npm cache clean           <-- ditto

```

Let's build it
```
$ npm -g install webpack     <-- Installs webpack util. Do not sudo this! Or anything node related.
...
└─┬ webpack@1.13.1 
  ├── acorn@3.2.0 
  ├─┬ node-libs-browser@0.5.3
  │ └─┬ stream-browserify@1.0.0
  │   └─┬ readable-stream@1.1.14 
  │     └── isarray@0.0.1 
  └─┬ watchpack@0.2.9
    └── chokidar@1.5.2 
$ npm install                <-- again, do not sudo it. Will install all the things in
                                package.json in the local node_modules folder
...
``
