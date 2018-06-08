The Lemple-Ziv algorithm is a data compression algorithm based on the distribution of a string encoded into sub-strings over a final AB and the construction of a dynamic process dictionary.

By given a string, we'll go through each letter and see if it already exists in the tree. If not, add it to a tree; If so, look at the current string with the next letter and check whether the thread is in the tree. If not, add it to a tree;
Otherwise, we will continue to concatenate with the next one, and so on until the end of the string.

The development contains two stages:

The first step is building the tree according to most table, and defining normal behavior. To do this we will quantize, that is, convert the numeric data from the table to the string, with each cell in the table converted to a letter according to ranges. After a long string is formed, we will build the dictionary and finish building the tree. The next step in developing the method is to convert all remaining rows to strings, and search them in the tree. A row whose string does not exist in the tree will be labeled as an anomaly.

[Iter1](https://github.com/karinbe/Developing-Variety-Of-Methods-For-Identifying-Anomalies-/tree/master/Research%20Channels/Lempel%20Ziv/Iter1)

[Iter2](https://github.com/karinbe/Developing-Variety-Of-Methods-For-Identifying-Anomalies-/tree/master/Research%20Channels/Lempel%20Ziv/Iter2)

[Iter3](https://github.com/karinbe/Developing-Variety-Of-Methods-For-Identifying-Anomalies-/tree/master/Research%20Channels/Lempel%20Ziv/Iter3)

[Iter4](https://github.com/karinbe/Developing-Variety-Of-Methods-For-Identifying-Anomalies-/tree/master/Research%20Channels/Lempel%20Ziv/Iter4)

[Iter5](https://github.com/karinbe/Developing-Variety-Of-Methods-For-Identifying-Anomalies-/tree/master/Research%20Channels/Lempel%20Ziv/iter5)