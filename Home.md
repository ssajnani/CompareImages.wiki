Welcome to the CompareImages wiki!

This project was developed to allow for ease of two-image comparison from a csv of pairs of image paths. The  image comparison generates a similarity score that is stored in the output csv along with the time taken to gather the similarity score. 

For example: 
<br />Input CSV -
<br />image1,image2
<br />aa.png,ba.png
<br />ab.png,bb.png
<br />ac.png,bc.png
<br />ad.png,bd.png

<br />Output CSV - 
<br />image1,image,similar,elapsed
<br />aa.png,ba.png,0,0.006
<br />ab.png,bb.png,0.23,0.843
<br />ac.png,bc.png,0,1.43
<br />ad.png,bd.png,1,2.32

