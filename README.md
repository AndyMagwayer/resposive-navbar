# resposive-navbar

## Keep the menu toggle wired when reordering markup

In [the entry page](index.html), the label targets `nav-toggle`. The [mobile styles](style.css) match the checked input and later siblings, so placing the link list or burger control before the checkbox can break the toggle even when the label still switches the input. Keep them in the same parent and check the narrow layout after rearranging.
