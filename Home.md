Welcome to the CompareImages wiki!

This project was developed to allow for ease of two-image comparison from a csv of pairs of image paths. The  image comparison generates a similarity score that is stored in the output csv along with the time taken to gather the similarity score. 

For example: 
Input CSV -
image1,image2
aa.png,ba.png
ab.png,bb.png
ac.png,bc.png
ad.png,bd.png

Output CSV - 
image1,image,similar,elapsed
aa.png,ba.png,0,0.006
ab.png,bb.png,0.23,0.843
ac.png,bc.png,0,1.43
ad.png,bd.png,1,2.32

