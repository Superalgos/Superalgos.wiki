## Topics

* [Introduction](#introduction)
* [Hierarchies](#hierarchies)
* [Workspace](#workspace)

## Introduction

The Designer features a visual interface with icons representing *nodes*—data structures containing the information required to create trading intelligence and operate the platform.

Nodes are organized in hierarchical structures. These hierarchies are logical representations of how the concepts embodied by each node relate to each other. 

Nodes are *chained* by these relationships, which are visually represented by orange dotted lines. These lines may turn yellow or blue depending on certain visualization properties that the user may control, to be explained later on.

[![Chains-01](https://user-images.githubusercontent.com/13994516/71072991-d6692680-217f-11ea-808a-97ca7331b52e.gif)](https://user-images.githubusercontent.com/13994516/71072991-d6692680-217f-11ea-808a-97ca7331b52e.gif)

Save for a few exeptions, these relationships may be seen as *parent and offspring* relationships by which the head of the hierarchy is the parent of all nodes within it, and each node may be the parent of a *structure* of offspring. That is, a *structure of nodes* is a data structure composed of any node and its offspring.

There is a second type of relationship that may occur among pairs of nodes: *references*. They are visually represented by faint, grey dotted lines. A node may reference another node to obtain information from it. References are thoroughly explained in the [references](References) page.

[![References-01](https://user-images.githubusercontent.com/13994516/71074357-6ad48880-2182-11ea-9929-a873b7331c08.gif)](https://user-images.githubusercontent.com/13994516/71074357-6ad48880-2182-11ea-9929-a873b7331c08.gif)

## Hierarchies

There are three main types of hierarchies:

| Definitions |
| :---------: |
| ![definition](https://user-images.githubusercontent.com/13994516/70050815-236dca00-15d0-11ea-9c8d-304edd640c8d.png) | 

A *definition* is the head of the hierarchical data structure that contains nodes describing a trading system and its strategies.

| Network |
| :---------: |
| ![network](https://user-images.githubusercontent.com/13994516/66855353-59ed7800-ef83-11e9-8de9-db40971faa7b.png) |

The *network* represents the relationship of certain nodes with the physical location in which each of them lives or functions. For instance, a certain process my run in your machine, or some other *node* in the network.

| Teams |
| :---------: |
| ![team](https://user-images.githubusercontent.com/13994516/70050816-24066080-15d0-11ea-83c4-f16b71007ecb.png) |

Datasets and algorithms available through the platform are developed and maintained by *teams* of developers and/or analysts. Teams' hierarchies hold the nodes that make up these algorithms.

The heads of each of these hierarchies are represented by the corresponding icons surrounded by an ever-present white ring, so that they are easier to locate within the workspace.

[![Hierarchies](https://user-images.githubusercontent.com/13994516/70344641-70fd6780-185a-11ea-99bc-d62af0385756.gif)](https://user-images.githubusercontent.com/13994516/70344641-70fd6780-185a-11ea-99bc-d62af0385756.gif)

## Workspace

| Workspace |
| :---: |
| ![workspace](https://user-images.githubusercontent.com/13994516/70050818-24066080-15d0-11ea-8da2-28a8424c9609.png) |

The workspace is a concept that refers to the visual environment that contains:

* The above hierarchies with all of their nodes.

* Nodes that may be floating around, detached from the hierarchies.

* The information regarding the physical position and status of all nodes within the Designer, even those detached from the hierarchies.

You may think of the workspace as your desktop. It is not part of any of the hierarchies; instead, it contains them.

> **NOTE:** Backing up your workspace is the best way to store all the information within the Designer, ready to be deployed. Your workspace is saved at the browser level every time you make a change, but still, you should back up your workspace once in a while so that you can go back to past versions or recover from the occasional browser crash. You will learn how to backup your workspace in the next page.