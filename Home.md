Welcome to the SortingNotes wiki!

The short and dirty version: 

aHash and dHash (from http://www.hackerfactor.com/blog/?/archives/529-Kind-of-Like-That.html ) does not sort the images

phash (from the same site) sorts better, but runs much more slow. 

In my note form: 
Issues regarding the algorithms: 
Better hashing/signature: Needs to be longer and more detailed with what’s the content of the image.
8 bytes is not enough. 
Average hash and Difference hashing is not granular enough to put shots that sort of looks the same together and not be fooled by dark scenes



The next things to try is: 
Outputting the hash in an intelligent fashion: Can I make my program actually do the renaming in one step?

Hashing algorithms: 
Discrete wavelet transform
Fourier-Mellin transform
content based image hashing
All the hashes from https://sbrakl.wordpress.com/2015/02/05/love-affair-with-cbir-part-4/ (download the source and use it? See if the library function has something usable!
https://github.com/sbrakl/ImageCompare
https://en.wikipedia.org/wiki/List_of_CBIR_engines


The renaming and averaging functions (Rena, Imagemagick_average and ParallelExecutionForEach) are now complete.