+++
author = "Deep Mehta"
title = "SimpleDB Buffer Manager"
date = "2022-11-18"
description = "A Java database-systems coursework project on buffer lookup and reuse."
tags = ["databases", "java"]
+++

When a database needs a disk block, its buffer manager has to find the block in memory or choose a buffer to reuse. In this team coursework project, we implemented those two decisions separately in SimpleDB.

A map finds the buffer already assigned to a disk block. When a different block needs space, a priority queue selects an unpinned buffer using its log sequence number. The repository walks through a test that pins buffers, modifies them, and releases some of them to demonstrate which one gets reused.

**Repository:** [SimpleDB Buffer Manager](https://github.com/deep-mm/DBMS-Project2)
