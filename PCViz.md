# Usage #

## Getting additional information on genes or interactions ##
When you click on any of the genes or interactions within the network, on the panel to the left of the network, you will see information associated with that element (either a gene or an interaction):

![http://i.imgur.com/D5fInAf.gif](http://i.imgur.com/D5fInAf.gif)

## Extending the network of interest ##
You can click on any of the genes in the network and use the link on the right to add this gene to your genes of interest:

![http://i.imgur.com/bQKO4XT.gif](http://i.imgur.com/bQKO4XT.gif)

or you can use the text box at the top to enter your gene of interest:

![http://i.imgur.com/7TJe5ny.gif](http://i.imgur.com/7TJe5ny.gif)

## Filtering interactions ##
Once your network of interest gets loaded, you can use the `Settings` tab on the right to customize it, for example filtering out some of the edges and nodes:

![http://i.imgur.com/AZDa5ew.gif](http://i.imgur.com/AZDa5ew.gif)

## Changing the query type ##
By default, PCViz shows the neighborhood of your genes of interest; but when you have more than one genes, you might simply want to get the interactions that connect your genes of interest. This also reduces the complexity of the network:

![http://i.imgur.com/FEsh6zu.gif](http://i.imgur.com/FEsh6zu.gif)

## Adding cancer-related alteration data to the network ##
PCViz can retrieve alteration frequencies from a variety of cancer studies via [cBioPortal](cBioPortal)(http://cbioportal.org)'s knowledge-base. When you load a network on PCViz, you can click on the `Context` tab on the right panel and select a cancer study and alteration profile (such as mutations, copy-number alterations or gene expression) that you want to investigate. When you add a cancer study to your context, PCViz will immediately show alteration frequencies for genes in your network. The alteration frequency is represented by the color on each gene:

![http://i.imgur.com/CCqqB1l.gif](http://i.imgur.com/CCqqB1l.gif)

you can load multiple cancer studies as context in which case the alteration frequency is calculated across all studies in your context. You can easily enable/disable a cancer study by clicking on its name under the `Context` menu and the alteration frequency information on the genes will be updated accordingly:

![http://i.imgur.com/AFyiQ4H.gif](http://i.imgur.com/AFyiQ4H.gif)
