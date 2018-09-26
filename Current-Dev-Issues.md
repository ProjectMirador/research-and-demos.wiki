Based on Drew's recent prototyping work:

## Do we need a custom DragNDrop implementation?
This is generally "solved", but had to throttle (RAF throttle) the "updateWindowPosition" event to reduce the "jankiness" in DragNDrop. The DragNDrop API is mainly for data entry... also requires ghost image that is creating an intermittent image not found. We may want to implement our own DragNDrop implementation if workarounds are not acceptable or too confusing for collaborators.  Explicit decision to not use React DnD. 

## Manifest list should not be clickable while loading. 
Trying to click a manifest link from ManifestList before it's loaded will make it die. 

## All Window-related requests need status to be managed in Redux. 
I want to display a spinner while the thumbnail loads.
If I click Next, I want it to show the page that I'm on. 
Dozens of requests that the window may be waiting on. 




