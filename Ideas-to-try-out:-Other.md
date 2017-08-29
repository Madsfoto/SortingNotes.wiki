Find average intensity -> number of pixels under + above => rename as Intensity_Under_Above  

---

After resampling the images to some common resolution, you could use a Wavelet Decomposition and compare the coefficients of this decomposition instead of the images themselves. Comparing only the first N coefficients will make this method more robust to noise and other artifacts.
---


resize the picture to 16x16 pixel
16x16 resized

reduce colors to black/white (which equals true/false in this console output)
enter image description here

read the boolean values into List<bool> - this is the hash
Code:

public static List<bool> GetHash(Bitmap bmpSource)
{
    List<bool> lResult = new List<bool>();         
    //create new image with 16x16 pixel
    Bitmap bmpMin = new Bitmap(bmpSource, new Size(16, 16));
    for (int j = 0; j < bmpMin.Height; j++)
    {
        for (int i = 0; i < bmpMin.Width; i++)
        {
            //reduce colors to true / false                
            lResult.Add(bmpMin.GetPixel(i, j).GetBrightness() < 0.5f);
        }             
    }
    return lResult;
}
I know, GetPixel is not that fast but on a 16x16 pixel image it should not be the bottleneck.

compare this hash to hash values from other images and add a tolerance.(number of pixels that can differ from the other hash)
Code:

List<bool> iHash1 = GetHash(new Bitmap(@"C:\mykoala1.jpg"));
List<bool> iHash2 = GetHash(new Bitmap(@"C:\mykoala2.jpg"));

//determine the number of equal pixel (x of 256)
int equalElements = iHash1.Zip(iHash2, (i, j) => i == j).Count(eq => eq);
So this code is able to find equal images with:

different file formats (e.g. jpg, png, bmp)
rotation (90, 180, 270) - by changing the iteration order of i and j
different dimensions (same aspect is required)
different compression (tolerance is required in case of quality loss like jpeg artifacts) - you can accept a 99% equality to be the same image and 50% to be a different one.
Update / Imporvements:

after using this method for a while i noticed a few improvements that can be done

replacing GetPixel for more performance
using the exeif-thumbnail instead of reading the whole image for a performance improvement
instead of setting 0.5f to differ between light and dark - use the median brightness of all 256 pixels. Otherwise dark/light images are assumed to be the same and it enables to detect images which have a changed brightness.
if you need fast calculations, use bool[] or List<bool> if you need to store a lot hashes with the need to save memory, use a Bitarray

---


