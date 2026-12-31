This folder is for me to track learning progress and store reviews.

* Benders -> (uncertainty) -> L-shaped -> (integer subproblem) -> integer L-shaped (Saw this on Penghui Guo (https://or.stackexchange.com/users/8718/penghui-guo), Understanding the L-shaped-method and the different variants of it, URL (version: 2023-10-26): https://or.stackexchange.com/q/11164)
* Nested BD: for multi-stage (stochastic) programming

Done:
1. Basic BD algorithm (part of Ragheb et al., 2017, reference 1)
2. More about BD, i.e., what the classic BD cannot do, and what other methods are introduced to fix that. (Ragheb et al., 2017, see reference 1). (12/30)

Next up:

2. L-shape method (Extension of BD method: BD for stochastic programming problems. (1/1))
   * Learning Materials: Benders Decomposition for Solving Two-stage Stochastic Optimization Models (Slides: https://web.archive.org/web/20220730224934/https://www.ima.umn.edu/2015-2016/ND8.1-12.16/25378) (Video: https://cdnapisec.kaltura.com/index.php/extwidget/preview/partner_id/1369852/uiconf_id/42156071/entry_id/0_vbur76bm/embed/dynamic)
   * A Python lib: https://benders.dev/latest/tutorials/lshaped.html
4. L-shaped method implementation
5. Integer L-shaped method
   * Learning Materials: (original paper) Laporte, G., & Louveaux, F. V. (1993). The integer L-shaped method for stochastic integer programs with complete recourse. Operations Research Letters, 13(3), 133–142. https://doi.org/10.1016/0167-6377(93)90002-X
   * Learning Materials: Angulo, G., Ahmed, S., & Dey, S. S. (2016). Improving the integer L-shaped method. INFORMS Journal on Computing, 28(3), 483–499. https://doi.org/10.1287/ijoc.2016.0695
   

Reference:
1. Ragheb Rahmaniani, Teodor Gabriel Crainic, Michel Gendreau, Walter Rei. (2017). The Benders decomposition algorithm: A literature review. European Journal of Operational Research, Volume 259, Issue 3, Pages 801-817. ISSN 0377-2217, https://doi.org/10.1016/j.ejor.2016.12.005.
