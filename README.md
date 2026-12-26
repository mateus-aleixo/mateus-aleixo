Machine learning projects I built on my own. Four have a live API.

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/mateus-aleixo/action-segmentation"><img src="assets/action-segmentation.png" width="397" alt="Ground truth and the predictions from I3D and DINOv2 features for three videos of making milk"></a><br><b><a href="https://github.com/mateus-aleixo/action-segmentation">action-segmentation</a></b><br>Labels what a person is doing in every frame of a breakfast video. It compares an image model (DINOv2) with the usual video features, which are still more accurate.</td>
<td width="50%" valign="top"><a href="https://github.com/mateus-aleixo/marketplace-recs"><img src="assets/marketplace-recs.png" width="397" alt="Grafana dashboard of the recommendation service during a replay of real traffic"></a><br><b><a href="https://github.com/mateus-aleixo/marketplace-recs">marketplace-recs</a></b><br>Predicts the next product a shopper will view, from 42 million real shop events. The right one is in its top 20 about half the time.<br><a href="https://recs-api-s3kndyc7za-ew.a.run.app/docs">live API</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/mateus-aleixo/maintenance-qa-agent"><img src="assets/maintenance-qa-agent.png" width="397" alt="Risk and answer rate of the conformal gate against its score threshold"></a><br><b><a href="https://github.com/mateus-aleixo/maintenance-qa-agent">maintenance-qa-agent</a></b><br>Answers questions from maintenance manuals, and declines most of the ones they can't answer.<br><a href="https://245evfkghe.execute-api.eu-west-1.amazonaws.com/docs">live search API</a></td>
<td width="50%" valign="top"><a href="https://github.com/mateus-aleixo/defect-segmentation"><img src="assets/defect-segmentation.png" width="397" alt="Defect masks on a metal nut at the naive and the conformal threshold"></a><br><b><a href="https://github.com/mateus-aleixo/defect-segmentation">defect-segmentation</a></b><br>Marks defects in photos of parts, then passes each part or sends it to a person.<br><a href="https://6s8ozlsit4.execute-api.eu-west-1.amazonaws.com/docs">live API</a></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/mateus-aleixo/despot-rl"><img src="assets/despot-rl.gif" width="397" alt="The trained agent playing a run of the simulator"></a><br><b><a href="https://github.com/mateus-aleixo/despot-rl">despot-rl</a></b><br>A simulator of Despot's Game, with the battles in Rust, and agents that learn to play it. My hand-written rules still beat them.</td>
<td width="50%" valign="top"><a href="https://github.com/mateus-aleixo/turbofan-rul"><img src="assets/turbofan-rul.png" width="397" alt="Predicted remaining useful life with 90% intervals for the FD004 test engines"></a><br><b><a href="https://github.com/mateus-aleixo/turbofan-rul">turbofan-rul</a></b><br>Predicts how long a jet engine has left, with a range around each estimate, on NASA's simulated data.<br><a href="https://aao1ufi805.execute-api.eu-west-1.amazonaws.com/docs">live API</a></td>
</tr>
</table>
