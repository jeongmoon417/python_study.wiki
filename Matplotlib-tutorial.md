
[Matplotlib tutorial Nicolas P. Rougier](http://www.labri.fr/perso/nrougier/teaching/matplotlib/)


## Figures
A figure is the windows in the GUI that has "Figure #" as title. Figures are numbered starting from 1 as opposed to the normal Python way starting from 0. This is clearly MATLAB-style. There are several parameters that determine what the figure looks like:
유저 인터페이스의 전체 윈도우, Figure #의 제목을 가짐

**Argument	Default        	           Description**
* num	        / 1	                   / number of figure (수)
* figsize 	/ figure.figsize	   / figure size in in inches (width, height) (인치 사이즈)
* dpi     	/ figure.dpi	           / resolution in dots per inch (인치 당 점)
* facecolor	/ figure.facecolor	   / color of the drawing background (배경색)
* edgecolor	/ figure.edgecolor	   / color of edge around the drawing background (모서리 색)
* frameon	/  True	                   / draw figure frame or not (프래임을 그릴지)

The defaults can be specified in the resource file and will be used most of the time. Only the number of the figure is frequently changed.

When you work with the GUI you can close a figure by clicking on the x in the upper right corner. But you can close a figure programmatically by calling close. Depending on the argument it closes (1) the current figure (no argument), (2) a specific figure (figure number or figure instance as argument), or (3) all figures (all as argument).

As with other objects, you can set figure properties with the set_something methods.

lternative.


## Subplots
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/subplot-horizontal.png)
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/subplot-vertical.png)
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/subplot-grid.png)
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/gridspec.png)



## Tick Locators
* NullLocator : tick 없음
* IndexLocator	: 도표의 값 베이스 수의 배수가 되는 곳
* FixedLocator	: 고정된 값
* LinearLocator	: 결정함 (determin the tick locations)
* MultipleLocator : 베이스 수의 배수가 되는곳
* AutoLocator : 좋은 곳의 n 이하의 간격을 선택	
* LogLocator : 로그 축에 장속 결정 (determine the tick locations for log axes)



## Other types of plots
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/plot.png)
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/scatter.png)
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/bar.png)
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/contour.png)
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/imshow.png)
![](http://www.labri.fr/perso/nrougier/teaching/matplotlib/figures/pie.png)
등등..