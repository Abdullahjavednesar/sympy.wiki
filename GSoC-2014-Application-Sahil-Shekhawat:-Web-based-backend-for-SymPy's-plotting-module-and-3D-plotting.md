**This proposal is still in progress.**
# **The Project**
## Project Synopsis 
Plotting module in SymPy is mainly based on <code>matplotlib</code> whose backend is **TkAGG**.Though Matplotlib's hooks into multiple backends work well for static images, but are cumbersome and unpredictable for more dynamic, interactive plots (for example, the animation toolkit still does not work with the MacOSX backend, and this is unlikely to improve any time soon). Also, SymPy's web-based sub-projects like Gamma and Live can not use it (They can if someone add matplotlib's support but then again interactivity issue will be there).<br>

To resolve this issue I propose a Web based backend for SymPy which will serve interactive plots to local users as well as to Gamma and Live. I will write this backend in Sympy itself so that this can further be developed and also the local users (who constitute about 99% of sympy's userbase) can use it too.<br>
Also, I will integrate Javascript libraries like Mathbox.js and dat.gui in Sympy for browser based 3D plotting. As, SymPy's code will include mathbox.js, it will not be dependent on anything like matplotlib which requires matplotlib to be installed locally(obviously)<br>

###Why Mathbox.js?
Mathbox.js is built on top of Three.js, which supports HTML5 Canvas2D and WebGL (if available),thus it is pretty fast on laptop and works on Andriod and Iphones and everything else with HTML5 canvas (All the O.S's and all the browsers, even IE7) .It also supports selecting individual objects in a 3D scene and moving them around which is useful for the interactive interface between the plot and the user. All of it will be done client side.</br>
Also, Mathbox.js already has what we need to render multivariable functions (cameras, lights, canvas etc) that's why i am using Mathbox.js instead of Three.js. Although, i will not use it as it is.

##Project Goals
1. Create a Python backend which will interact with SymPy and create a Json file.<br>
SymPy already have what we 

1. Pan the plot and load another region<br> 
For panning i want to use keyboard shortcuts along with mouse controls which will be same as Mathematica like for example <code>Shift+Drag</code> to pan the image and <code>Ctrl+Drag</code> to zoom in/out.<br>
2. Change the particular equation to plot another 3D plot in the browser itself<br>
This is also an existing SympyGamma <a href="https://github.com/sympy/sympy/issues/6512">issue</a><br>
3. Zooming the plot<br><br>
Just mouse controls can also be used like <code>wheel</code> for zooming<br>.
4. Rotate the plot with mouse, this is the basic function of Three.js and will not use dat.gui.<br>
This can be done by using <code>THREE.Vector</code> and <code>document.removeEventListener</code> functions. Three.js itself provide support for mouse gestures which i will integrate into SymPyGamma's module.<br>
5. See the graph better by Animation of flat surface to show its intersection with the plot for better clarity using <a href="https://github.com/unconed/ShaderGraph.js">ShaderGraph.js</a> [4].<br>
  i. 
###1. Python base for the Three.js backend
This python base will be the main body for the backend. It will create all the data which is necessary for plotting. Entire data set will be written which includes camera, light, scene and points generator. They all will be separate and will create separate json's so that when a user demand a change in any one of them only that part will need to recalculate which will be faster. This base will use <code>BaseBackend</code> of the SymPy's plotting module. User will also be able to change the segment's density (more density means more sharper plot) 

###2.Json ( link between Python and Javascript ) 
Python base will create a Json which will be specific to SymPy  by using Sympy's <code>BaseBackend</code> ( base class of sympy's plotting). This Json file will server as the feeder for JavaScript backend. For reference see what mathics have (see there discussionn <a href="https://groups.google.com/forum/#!topic/mathics-devel/r71v18mwwSk">here</a>)</br>

###3. JavaScript part
I will further write javascript which will use the json created by python to render the plot. This will be entirely separate from the main SymPy's code-base and Json will be the only link between sympy and JavaScript. The advantage to write the JavaScript into sympy itself is that the local users can also render the nice Three.js plots (see next part). and other project can also use the codes as it is.</br>

I want to point out the issue of time limit imposed by App engine on Live and Gamma. This is the main reason that i am not using python to create JavaScript directly because this will be problematic for them.

###4. Rendering JavaScript locally
I will use browser to render the javascript generated locally, (if the user wants it as he can always choose matplotlib plots ) due to their dynamic nature and the JS library that makes it possible. To do so I will write a server script which will pass the static files containing the sliders to the browser. These sliders will be used to change the parameters which users can define according to their will.
**Note**: This server will be small and will be used only locally. Gamma and Live will not use it.

###5. Interating dat.gui into the Three.js
Due to its present integration with Three.js i will write the sliders with dat.gui . this is an awesome library which directly plays with the Three.js to change it parameters which changes the plot Client Side,
This is the main reason that it **outperforms matplotlib**.

After implementing the above the user will have the option to"<br>

6.I will also customize dat.gui for the SymPyGamma look and feel.<br>

##Implementation of the Idea
Project will be in the following parts.
1. Three.js Frontend.
  a. Main Three.js script ( to read Json)
  b. Mouse Movements
  c. Keyboard Shorcuts
  d. Integrating Dat.gui 
2. Backend to link with SymPy ( Script to write Json for every part ,e.g. lighting, camera, points. etc.)
SymPy is very good in plotting and thus we don't need to configure Three.js to plot from scratch. SymPy 
will provide us the points of the plots which will be given to Three.js as JSON and Three.js will render
the graph by providing the surface to the points by using <code>THREE.JSONLoader</code> function of the Three.js. [6]<br>



##Demos
see: gsoc-demo-improving-sympygamma.appspot.com
I have created a Demo ( A plot of <code> cos(x)*cos(y)-cos(x-2*y)</code>) to show the implementation details. I think after doing this i can say that i have the basic knowledge and experience to pursue this idea. Even though I have just scratched the surface but still it gives a nice idea.<br>
It does not support mouse movements or keyboard's shortcut as of now, it is simply plotting a 3D plot using dat.gui and Three.js ,and I have also used Detector.js provided by "mrdoob/Three.js".<br>
The plotting.js can be configured further to increase or decrease the number of segments in the graph which is another feature for the users.



##Timeline
I am wiling to work as much time as an objective require with atleast 40hours/week.Also, i will be sending a pull request after each objective is achieved which is normally within every 1-2 week.

###Community Bonding Period
  * Work on a Script ( basically a Django view ) which will mimic an app which is deployed using logging. It will use matplotlib from the working system so that testing and finding errors for matplotlib can also be done on development server.[2]
  * write out the structure of the basic classes and functions to carry out the operations.
  * Keep on Experimenting with  MAtplotlib on App Engine and Three.js.

### Week 1
  * 

## Problems which will occur while implementing and how i will tackle them
* Matplotlib on Google App Engine is experimental only and is not supported on development server which makes its development very slow because we cannot figure out the errors and uploading it everytime is just not feasible. For that i will write a script during community bonding period as a workaround to make it possible to detect error and test locally.
* Google App Engine does not support interactivity feature of Matplotlib so making it change parameter will not be good and will use Three.js plot instead of matplotlib.

## Myself
### Personal Details
**Name**: <a href="http://sahilshekhawat.wordpress.com/">Sahil Shekhawat</a>

**University**: <a href="iiitd.ac.in">Indraprastha Institute of Information Technology</a>

**Email**: sahilshekhawat01@gmail.com

**Github**: <a href="https://github.com/sahilshekhawat">sahilshekhawat</a>

**Profile**:<a href="https://home.iiitd.edu.in/~sahil13083">My University webpage</a>

### Background

Hi everyone!,I am a first year Computer Science student at Indraprastha Institute of Information Technology, Delhi, India. During my High School, I have extensively used Wolfram|Alpha and this is what excites me about **SymPyGamma**.The fact that,now I can develop and design it the way I always wanted the Wolfram|Alpha to work is the most Awesome part! Wolfram|Alpha's 3D plotting is not very nice, at-least not in the free version. You can  use their interactivity **CDF plugin** for browsers only in the pro version.

### Coding skills
<p>I have done coding mainly in Python and C. I have been using Python from the past 1 year and I like Python because being a Python Programmer, I can complete a task in 2 months which takes a year in C++ or Java and its Dynamic typed nature is fantastic.</p>
<p>I started Web Development soon after starting Python using frameworks like Django hosted on Google App Engine in our Software Development club.Also, I started using GIT after being involved in SymPy community and now I can use it quite well and during that period I became familiar with the SymPyGamma's codebase and coding styles.</p>
<p>I belong to the Churches of Emacs.I started using Emacs about 6 months back firstly,It took a lot of time to understand the core and practice the keys but now it feels pretty awesome.I barely need to exit it.</P>
<p>I will mainly use JavaScript and Python during my project and I feel very comfortable with both, Due to my experience with Web Development.</p>

## My contributions to SymPy community

* (**Unmerged**) ``Implementing issue 22 of SymPyGamma11`` <a href="https://github.com/sympy/sympy_gamma/pull/32">#32</a>: <br>
Adding the feature to download and share the entire result as IPython Notebook and storing that result as GIST for future reference.currently I am writing codes to interact with REST api of GITHUB so that not only we can store the results as GIST but also query them based on their input so that we can provide faster results and also provide suggestions to users which will improve their queries and our result set.

* (**Unmerged**) ``Fixing the issue #7010 by making the count_ops() function to work with logic functions also``<a href="https://github.com/sympy/sympy/pull/7303">#7303</a>: <br>  **PATCH REQUIREMENT**<br>
Adding the Logic functions to used as operations in <code>count_ops()</code> attribute.

* (**Rejected**) ``Rejected pull request of the issue #7010`` <a href="https://github.com/sympy/sympy/pull/7251">#7251</a>: <br>
I closed this pull due to bad code quality but i learned how to run tests before commiting and debug it.

* (**Merged**) ``Ordering factorint factors and making the SymPyGamma's arrows clickable`` <a href="https://github.com/sympy/sympy_gamma/pull/33">#33</a>: <br>
fixed the <a href="https://github.com/sympy/sympy_gamma/issues/30">Issue 30</a> by ordering the fatorint factors and making the arrow in examples, clickable.The issue were very simple to fix but it exposed me to the code structure of SymPy Gamma.

## Myself
### Personal Details
**Name**: <a href="http://sahilshekhawat.wordpress.com/">Sahil Shekhawat</a>

**University**: <a href="iiitd.ac.in">Indraprastha Institute of Information Technology</a>

**Email**: sahilshekhawat01@gmail.com

**Github**: <a href="https://github.com/sahilshekhawat">sahilshekhawat</a>

**Profile**:<a href="https://home.iiitd.edu.in/~sahil13083">My University webpage</a>

### Background

Hi everyone!,I am a first year Computer Science student at Indraprastha Institute of Information Technology, Delhi, India. During my High School, I have extensively used Wolfram|Alpha and this is what excites me about **SymPyGamma**.The fact that,now I can develop and design it the way I always wanted the Wolfram|Alpha to work is the most Awesome part! Wolfram|Alpha's 3D plotting is not very nice, at-least not in the free version. You can  use their interactivity **CDF plugin** for browsers only in the pro version.

### Coding skills
<p>I have done coding mainly in Python and C. I have been using Python from the past 1 year and I like Python because being a Python Programmer, I can complete a task in 2 months which takes a year in C++ or Java and its Dynamic typed nature is fantastic.</p>
<p>I started Web Development soon after starting Python using frameworks like Django hosted on Google App Engine in our Software Development club.Also, I started using GIT after being involved in SymPy community and now I can use it quite well and during that period I became familiar with the SymPyGamma's codebase and coding styles.</p>
<p>I belong to the Churches of Emacs.I started using Emacs about 6 months back firstly,It took a lot of time to understand the core and practice the keys but now it feels pretty awesome.I barely need to exit it.</P>
<p>I will mainly use JavaScript and Python during my project and I feel very comfortable with both, Due to my experience with Web Development.</p>

## My contributions to SymPy community

* (**Unmerged**) ``Implementing issue 22 of SymPyGamma11`` <a href="https://github.com/sympy/sympy_gamma/pull/32">#32</a>: <br>
Adding the feature to download and share the entire result as IPython Notebook and storing that result as GIST for future reference.currently I am writing codes to interact with REST api of GITHUB so that not only we can store the results as GIST but also query them based on their input so that we can provide faster results and also provide suggestions to users which will improve their queries and our result set.

* (**Unmerged**) ``Fixing the issue #7010 by making the count_ops() function to work with logic functions also``<a href="https://github.com/sympy/sympy/pull/7303">#7303</a>: <br>  **PATCH REQUIREMENT**<br>
Adding the Logic functions to used as operations in <code>count_ops()</code> attribute.

* (**Rejected**) ``Rejected pull request of the issue #7010`` <a href="https://github.com/sympy/sympy/pull/7251">#7251</a>: <br>
I closed this pull due to bad code quality but i learned how to run tests before commiting and debug it.

* (**Merged**) ``Ordering factorint factors and making the SymPyGamma's arrows clickable`` <a href="https://github.com/sympy/sympy_gamma/pull/33">#33</a>: <br>
fixed the <a href="https://github.com/sympy/sympy_gamma/issues/30">Issue 30</a> by ordering the fatorint factors and making the arrow in examples, clickable.The issue were very simple to fix but it exposed me to the code structure of SymPy Gamma.

## Myself
### Personal Details
**Name**: <a href="http://sahilshekhawat.wordpress.com/">Sahil Shekhawat</a>

**University**: <a href="iiitd.ac.in">Indraprastha Institute of Information Technology</a>

**Email**: sahilshekhawat01@gmail.com

**Github**: <a href="https://github.com/sahilshekhawat">sahilshekhawat</a>

**Profile**:<a href="https://home.iiitd.edu.in/~sahil13083">My University webpage</a>

### Background

Hi everyone!,I am a first year Computer Science student at Indraprastha Institute of Information Technology, Delhi, India. During my High School, I have extensively used Wolfram|Alpha and this is what excites me about **SymPyGamma**.The fact that,now I can develop and design it the way I always wanted the Wolfram|Alpha to work is the most Awesome part! Wolfram|Alpha's 3D plotting is not very nice, at-least not in the free version. You can  use their interactivity **CDF plugin** for browsers only in the pro version.

### Coding skills
<p>I have done coding mainly in Python and C. I have been using Python from the past 1 year and I like Python because being a Python Programmer, I can complete a task in 2 months which takes a year in C++ or Java and its Dynamic typed nature is fantastic.</p>
<p>I started Web Development soon after starting Python using frameworks like Django hosted on Google App Engine in our Software Development club.Also, I started using GIT after being involved in SymPy community and now I can use it quite well and during that period I became familiar with the SymPyGamma's codebase and coding styles.</p>
<p>I belong to the Churches of Emacs.I started using Emacs about 6 months back firstly,It took a lot of time to understand the core and practice the keys but now it feels pretty awesome.I barely need to exit it.</P>
<p>I will mainly use JavaScript and Python during my project and I feel very comfortable with both, Due to my experience with Web Development.</p>

## My contributions to SymPy community

* (**Unmerged**) ``Implementing issue 22 of SymPyGamma11`` <a href="https://github.com/sympy/sympy_gamma/pull/32">#32</a>: <br>
Adding the feature to download and share the entire result as IPython Notebook and storing that result as GIST for future reference.currently I am writing codes to interact with REST api of GITHUB so that not only we can store the results as GIST but also query them based on their input so that we can provide faster results and also provide suggestions to users which will improve their queries and our result set.

* (**Unmerged**) ``Fixing the issue #7010 by making the count_ops() function to work with logic functions also``<a href="https://github.com/sympy/sympy/pull/7303">#7303</a>: <br>  **PATCH REQUIREMENT**<br>
Adding the Logic functions to used as operations in <code>count_ops()</code> attribute.

* (**Rejected**) ``Rejected pull request of the issue #7010`` <a href="https://github.com/sympy/sympy/pull/7251">#7251</a>: <br>
I closed this pull due to bad code quality but i learned how to run tests before commiting and debug it.

* (**Merged**) ``Ordering factorint factors and making the SymPyGamma's arrows clickable`` <a href="https://github.com/sympy/sympy_gamma/pull/33">#33</a>: <br>
fixed the <a href="https://github.com/sympy/sympy_gamma/issues/30">Issue 30</a> by ordering the fatorint factors and making the arrow in examples, clickable.The issue were very simple to fix but it exposed me to the code structure of SymPy Gamma.

## Myself
### Personal Details
**Name**: <a href="http://sahilshekhawat.wordpress.com/">Sahil Shekhawat</a>

**University**: <a href="iiitd.ac.in">Indraprastha Institute of Information Technology</a>

**Email**: sahilshekhawat01@gmail.com

**Github**: <a href="https://github.com/sahilshekhawat">sahilshekhawat</a>

**Profile**:<a href="https://home.iiitd.edu.in/~sahil13083">My University webpage</a>

### Background

Hi everyone!,I am a first year Computer Science student at Indraprastha Institute of Information Technology, Delhi, India. During my High School, I have extensively used Wolfram|Alpha and this is what excites me about **SymPyGamma**.The fact that,now I can develop and design it the way I always wanted the Wolfram|Alpha to work is the most Awesome part! Wolfram|Alpha's 3D plotting is not very nice, at-least not in the free version. You can  use their interactivity **CDF plugin** for browsers only in the pro version.

### Coding skills
<p>I have done coding mainly in Python and C. I have been using Python from the past 1 year and I like Python because being a Python Programmer, I can complete a task in 2 months which takes a year in C++ or Java and its Dynamic typed nature is fantastic.</p>
<p>I started Web Development soon after starting Python using frameworks like Django hosted on Google App Engine in our Software Development club.Also, I started using GIT after being involved in SymPy community and now I can use it quite well and during that period I became familiar with the SymPyGamma's codebase and coding styles.</p>
<p>I belong to the Churches of Emacs.I started using Emacs about 6 months back firstly,It took a lot of time to understand the core and practice the keys but now it feels pretty awesome.I barely need to exit it.</P>
<p>I will mainly use JavaScript and Python during my project and I feel very comfortable with both, Due to my experience with Web Development.</p>

## My contributions to SymPy community

* (**Unmerged**) ``Implementing issue 22 of SymPyGamma11`` <a href="https://github.com/sympy/sympy_gamma/pull/32">#32</a>: <br>
Adding the feature to download and share the entire result as IPython Notebook and storing that result as GIST for future reference.currently I am writing codes to interact with REST api of GITHUB so that not only we can store the results as GIST but also query them based on their input so that we can provide faster results and also provide suggestions to users which will improve their queries and our result set.

* (**Unmerged**) ``Fixing the issue #7010 by making the count_ops() function to work with logic functions also``<a href="https://github.com/sympy/sympy/pull/7303">#7303</a>: <br>  **PATCH REQUIREMENT**<br>
Adding the Logic functions to used as operations in <code>count_ops()</code> attribute.

* (**Rejected**) ``Rejected pull request of the issue #7010`` <a href="https://github.com/sympy/sympy/pull/7251">#7251</a>: <br>
I closed this pull due to bad code quality but i learned how to run tests before commiting and debug it.

* (**Merged**) ``Ordering factorint factors and making the SymPyGamma's arrows clickable`` <a href="https://github.com/sympy/sympy_gamma/pull/33">#33</a>: <br>
fixed the <a href="https://github.com/sympy/sympy_gamma/issues/30">Issue 30</a> by ordering the fatorint factors and making the arrow in examples, clickable.The issue were very simple to fix but it exposed me to the code structure of SymPy Gamma.



##References
1. https://developers.google.com/appengine/docs/python/tools/libraries27#matplotlib
2. http://code.activestate.com/recipes/578393-gae-matplotlib-demo/
  This is the workaround for the unsupported matplotlib support on app engine for webapp2.
3. http://workshop.chromeexperiments.com/examples/gui/#1--Basic-Usage
  A nice demo for the usage of dat.gui. I haven't used dat.gui in my own demo because this link is very good
  demo in its own to show what i intend to do.
4. https://github.com/unconed/ShaderGraph.js
  Shading library to let the user see the graph more clearly.
5. https://github.com/unconed/MathBox.js/
  This is a nice example of what i wish to achieve. It uses Shader.js and Three.js.
6. http://stackoverflow.com/questions/15362177/reading-an-array-of-points-from-a-json-file
  This discussion shows that how can we send the points from the Sympy to Three.js as Json.
7. https://groups.google.com/forum/#!topic/mathics-devel/r71v18mwwSk
  This discussion of the Mathics developers is where i started from.Its nice and show how they started 3D                                                plotting.