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
Content based image hashing  
All the hashes from https://sbrakl.wordpress.com/2015/02/05/love-affair-with-cbir-part-4/ (download the source and use it? See if the library function has something usable!  
https://github.com/sbrakl/ImageCompare  
https://en.wikipedia.org/wiki/List_of_CBIR_engines  


Getting the histogram of an image converted to grayscale (Rec. 601 luma versus Rec. 709), written as hex values (because the values are represented as x0,y0 x1,y1 x2,y2 etc, where yn is the amount of pixels in the image with xn intensity) (if taken as percentage of the total pixels * 255).  
This will create a 512 char filename.    
Binning or a weighted binning could be used to bring that down to a reasonable number of chars. 


Rec. 601 luma versus Rec. 709  
R:0.299  0.2126  
G:0.587  0.7152  
B:0.114  0.0722  

The renaming and averaging functions (Rena, Imagemagick_average and ParallelExecutionForEach) are now complete.