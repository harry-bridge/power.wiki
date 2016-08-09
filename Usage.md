# Files
All the information used to generate the network is contained within these 4 files:

- nodes.json
- links.json
- def_nodes.json
- def_links.json

# Adding distros and sources
def_node.json and def_link.json are two JSON lists that contain definitions for the network.
def_node.json defines what distros can be used in the network and sets what I/O each distro has.

```json
"exampleDist": {
    "in": "powerlock",
    "out": [
      {
        "count": 1, 
        "port": "63/3"
      }
    ]
  }
```

The names for the ports are defined in 
