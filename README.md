<img src="banner.png" alt="Banner with the name kkkaxia, the words computer vision, data, backend, and a street photo on which a network marked two buses and four cars" width="100%">

I am a master's student of computer science at Lublin University of Technology, specialising in AI engineering, and I have an engineer's degree in
computer science with a specialisation in software engineering. In the summer of 2026 I worked as a Junior Computer Vision / ML Engineer.

Studiuję informatykę na Politechnice Lubelskiej (studia magisterskie, specjalność inżynieria sztucznej inteligencji), a latem 2026 pracowałam jako
Junior Computer Vision / ML Engineer.

## Projects

### [Computer vision labs](https://github.com/kkkaxia/computer-vision-labs)

Ten labs, from single pixels to object detection, each checked against a known answer. On 300 labelled photos YOLOX-s finds 66% of the people and cars
at a threshold of 0.25, and 74% of its boxes are correct. The bus in the animation is not counted, because the labels list only people and cars.

<a href="https://github.com/kkkaxia/computer-vision-labs"><img src="computer-vision-labs.gif" alt="Street photo with boxes around people and cars. At a threshold of 0.25 eight boxes are correct, two are wrong and two objects are missed. Then the threshold goes up from 0.02 to 0.90 and the boxes disappear" width="100%"></a>

### [Hand gesture recognition](https://github.com/kkkaxia/hand-gesture-recognition)

A network watches a short video and names one of 13 gestures. For 13 people it has never seen it is right in 88.3% of 1,101 cases.
The network watches the video, and the animation shows only the points of the hand, because the recordings are not published. Part of an engineering
thesis, a pair project.

<a href="https://github.com/kkkaxia/hand-gesture-recognition"><img src="hand-gesture-recognition.gif" alt="A moving hand drawn from 21 points, next to it the three likeliest answers of the network after every frame. Three gestures end with the right answer, a double click with two fingers ends with a wrong one" width="100%"></a>

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/kkkaxia/machine-learning-labs"><img src="machine-learning-labs.png" alt="Two lines: accuracy on random numbers reaches 78% with an evaluation mistake and stays at 49% without it" width="100%"></a><br><b><a href="https://github.com/kkkaxia/machine-learning-labs">Machine learning labs</a></b><br>Columns chosen before the split make a model look 78% accurate on random numbers. Without this mistake it gets 49%, close to the right answer of 50%.</td>
<td width="50%" valign="top"><a href="https://github.com/kkkaxia/lublin-pharmacy-access"><img src="lublin-pharmacy-access.png" alt="Map of Lublin with circles of 500 m around pharmacies, which cover 32% of its area" width="100%"></a><br><b><a href="https://github.com/kkkaxia/lublin-pharmacy-access">Pharmacy access in Lublin</a></b><br>Lublin has 136 pharmacies, but only 32% of its area lies within 500 m of one. There is an <a href="https://kkkaxia.github.io/lublin-pharmacy-access/map/">interactive map</a>. Pair project.</td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/kkkaxia/hurtownia-kawiarni"><img src="hurtownia-kawiarni.png" alt="Two bars: a discount on cappuccino with cheesecake pays off if at least 38.1% of coffee buyers add the cake, on filter coffee with oatmeal if 2.9% add the oatmeal" width="100%"></a><br><b><a href="https://github.com/kkkaxia/hurtownia-kawiarni">Data warehouse of a coffee shop chain</a></b><br>The most popular pair is not the best bundle: its discount pays off only if at least 38.1% of coffee-only customers take it. For the best one 2.9% is enough. The sales are synthetic. Pair project, mostly in Polish.</td>
<td valign="top"><a href="https://github.com/kkkaxia/dark-souls-databases"><img src="dark-souls-databases.png" alt="Graph of bosses, places and items with all shortest paths from Priscilla to Gwyn, six steps long" width="100%"></a><br><b><a href="https://github.com/kkkaxia/dark-souls-databases">Dark Souls in two databases</a></b><br>MongoDB and Neo4j get the same twelve questions in 1,027 variants, and all their answers agree with plain Python. There is a <a href="https://kkkaxia.github.io/dark-souls-databases/">live page</a>. Pair project.</td>
</tr>
</table>

Also here: [school-gradebook](https://github.com/kkkaxia/school-gradebook) (Java, Spring Boot),
[mlops-labs](https://github.com/kkkaxia/mlops-labs) (DVC, MLflow),
[llm-prompting-labs](https://github.com/kkkaxia/llm-prompting-labs) (twelve labs and three apps on small open models),
[ai-databases-labs](https://github.com/kkkaxia/ai-databases-labs) (pandas, polars, MongoDB, Neo4j),
[data-mining-labs](https://github.com/kkkaxia/data-mining-labs) (scikit-learn, PostgreSQL),
[docker-labs](https://github.com/kkkaxia/docker-labs) (Docker, Compose).

## Tools used in these repositories

- **Computer vision:** OpenCV, PyTorch, ONNX Runtime, Keras, MediaPipe, scikit-image
- **Data and models:** Python, NumPy, pandas, scikit-learn, GeoPandas, MLflow, DVC, Optuna, Power BI
- **Databases:** PostgreSQL, MongoDB, Neo4j
- **Backend:** Java, Spring Boot, Vaadin, Docker, GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/kateryna-zinchuk-951a0134a) | [mail@kkkaxia.com](mailto:mail@kkkaxia.com)

<sub>Banner: photo by SgTransport, [Mercedes-Benz O405G Hispano Mk2](https://www.flickr.com/photos/sgtransport/8195678412/),
[CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), cropped, number plates blurred, boxes added. The banner shows every box that YOLOX-s
found in this part of the photo with a confidence of at least 0.6. Animation of the threshold: photo by Elliott Brown,
[Golders Green Road](https://www.flickr.com/photos/ell-r-brown/7871818696/), CC BY 2.0, cropped, boxes added. Hand points: made with MediaPipe from the
videos of [IPN Hand](https://gibranbenitez.github.io/IPN_Hand/) by G. Benitez-Garcia et al., [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Map: OpenStreetMap contributors, ODbL.</sub>
