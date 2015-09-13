Welcome to the LaneDetection wiki!
Methodology:




		








A) Selection of Region of Interest:

Many papers deal with finding the vanishing point of the image and considering only the region below as ROI. Computing vanishing point is not a trivial task and requires additional computational process. We exploited the mounted camera's property which is so placed that nearly bottom half of the image is the road.

By doing so we don’t need to find the vanishing point and the bottom half of the image is taken into account for further processing. It gives a nice approximation considering the computational overhead required for calculating vanishing point.


B) Pre-processing of the ROI:

Unlike day time images, night vision barely provides with any color property of the image which would have otherwise provided us with unique colour set for lane. Along with only meagre hue variation and low saturation levels even the brightness variation of such images is very delicate and highly dependent on external lighting (like street lamps, vehicle’s tail/head lamp, signals and the glare because of all these).

To get the intensity value of each pixel, we change the color space from RGB to Black and white using the following equation:

		Gray = (Red * 0.299 + Green * 0.587 + Blue * 0.114)

This helps in faster computation without rejecting any valuable information. Bad lighting conditions can make the image harder to process and might result in false results. To avoid this, median filtering was applied. A square kernel of window size 5 was taken and passed over the entire image. The pixel lying in the centre was then replaced with the median value in the kernel. It helped in removing any susceptible noise while maintaining edges. The resultant ROI image’s contrast and brightness values were modified to enhance the gradient changes and other boundary features. 

C) Probable lane marking segmentation: 
Primary step in the lane marking detection is to identify probable lane marking segments. Proper selection is inevitable as it will serve the basis of further processing. Edge detection techniques (eg. Canny and sobel) and thresholding (global and locally adaptive) were possible approaches but both had their own limitations over here. Canny results in either over-dividing the image region or under-dividing it. It doesn’t take into account the property of expanded neighbourhood. Edges are detected only based on the immediate surroundings. Dynamic threshold for the entire image using Otsu's method failed because of the varying light conditions in the entire image. Intensity of lane segments themselves varied widely from regions near the headlights/tail lights of the vehicles to shadowed area, whereas adaptive thresholding detected many noise apart from lane markings.


█(d1=I(x,y)-I(x-δ,y)@d2=I(x,y)-I(x+δ,y)@D=d1+d2-|(I(x+δ,y)-I(x-δ,y))|@@L=0.5*I(x,y) )


L(x,y)={█(if(d1>0 and d2>0 and D>L)           255@else                                                                         0)}


The possible lane markings were selected based on the above parameters. δ Represents the lane width. The lane being brighter in intensity relative to its sides, only if both sides are darker and the sum of the intensity value difference on either side is between a given range then only the pixel is considered as a part of lane segment. The range was calculated using numerous sample point and plotting them. It was found to vary between the 0.25 and 0.75 based on output image’s lighting conditions, which after pre-processing the image for better contrast and brightness can be ideally chosen to be around 0.5.  Any difference less than that come under noise or non-lane parts. The lane width varies based on distance because of the perspective. Near the base it’s maximum whereas near the vanishing point it’s minimal. Lane width at any row(r) of the image is calculated using the following formula:
		

█(δ_r=min+(max-min)*((r-r_vanishingpoint ))/((r_total-r_vanishingpoint ) )+ ε@)


max and min represent the maximum and minimal lane width possible in the given image.
Keeping ε value 5 helps in avoiding noises. Max value is dependent on the image size and the mounted camera's position. If the camera is kept very low then because of high perspective and being closer to lane, lane width will be larger near the base as compared to the time when camera is mounted on the top. Minimum by default always remains 0 at vanishing point; otherwise it can be adjusted if required. Once max is set, the above formula can be used to get lane width at varying distances dynamically. Dynamically changing the lane width helps in accurate selection of lanes.
 
D) Selecting only possible lane segments from above processed image:

The above segmentation process often selects other unwanted noise or regions similar to lane (eg, milestones, edges of vehicles, railings, trees, lampposts, headlight glare etc.).

We exploited the geometric features of a lane segment and based on its property we selected only valid segments. First of all contours were selected from the above binary image using the 
[Suzuki85] algorithm1.Then a minimum area rectangle was drawn around it to get its orientation, length and breadth properties.


Lane segment properties taken into consideration were:

	Segment area. Area of segments below minArea threshold denote unwanted object  and hence were rejected.
	Ratio of sides. Being a line segment, the ratio of its length to breadth should be greater than 4:1 at least. Only segments with higher ratio were taken into account. Segments having area less than certain threshold but more than minArea can possibly represent small broken centre lane markings and hence ratio for them was brought down to 2:1.
	Orientation. Lane segments by the virtue of their nature are never close to horizontal (unless extremely steep turn is encountered). This property helped us in removing highlighted vehicle bumpers and other segments which were otherwise being treated as false positives.
	Vertical lane segments are possible only if the vehicle is on the lane, in such cases the lane segment will be near the bottom centre region of the image only. Every other vertical segment detected cannot be lanes hence are discarded.
	A min area rectangle was bounded to the detected segment. Lane being very close to rectangles, if the segment area was not close to area of bounding rectangle then the segment was rejected.

The lane segments were the resultant segments that passed the above test. Minor false positives still remained but those can be easily avoided by further process.
