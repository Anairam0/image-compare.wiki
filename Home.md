# Instructions to use the Compare ImagesProgram

The Compare file program it´s a console application.
Requisites:
The CVS input file should have the following characteristics:

- Contain 2 fields: Image 1 and Image 2 with N records(the name of images). 
- The name of the images will include its absolute path.

Example of the file

<img width="332" alt="testImage_Comparer" src="https://user-images.githubusercontent.com/19366361/64875746-14f0c180-d624-11e9-92b3-4858f69ec94c.PNG">



Outputs: 
In the CVS resulting you will find the following 4 fields:
 
_Image1_, _Image2:_ The same as the input file (names of the files).

_Similar:_ Indicate is the images are the same, where 0 is **Complete Match** and 1 is **No Match**
_Elapsed:_  Indicates the time that took to do the comparison.


To compare files you need to follow the following steps:

1. Clone this repository and open in Visual Studio (Recomended 2019) and you must have installed .Net core 2.2.
2. Run the project and wait for the console application to be launched
2. Insert the path of the folder where it is going to be located the file to be processed and also the file name.
3. In the same folder, you will find the results of the comparing process 



