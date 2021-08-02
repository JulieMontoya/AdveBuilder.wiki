# Bit Stream Compression

At the heart of the AdveBuilder engine is an uncompression scheme based on treating memory as a stream of bits that can be accessed sequentially from a given starting address.  This is then used in two different ways.

## Huffman Tree Text Compression

A host-side tool generates a Huffman tree from the text in the game database, optimised for the frequencies of each character:  the more commonly each character occurs, the shorter its code.

Each node on the uncompression tree is represented by 2 bytes.  The first is _either_ the node number of its left child; _or_ if its left child is a leaf node, its payload OR &80.  The second is likewise either the node number of its right child, or if its right child is a leaf node, its payload OR &80.

## Variable Bit Length Records

Room and object records are bit-packed in a way that minimises space usage.

