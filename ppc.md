
## Predictor Predictor Corrector scheme

*from Kunz et al.*, 2014

Initially, all quantities are known at time step `n`, that is **E**, **B**, **J**, N, **V**, **x**, **v**. Uppercase are for fields, lowercase are for particles quantities.
In 3 main steps :

### Predictor-1 :

* **B**p1[`n+1`] with Maxwell-Faraday using **B**[`n`] \& **E**[`n`]
* **J**p1[`n+1`] with Maxwell-Ampère using **B**p1[`n+1`]
* **E**p1[`n+1`] with Ohm's law using **B**p1[`n+1`], N(`n`), **V**(`n`), **J**p1(`n+1`)

and then build **E** \& **B** at `n+1/2`

* **B**p1[`n+1/2`] = 1/2 (**B**[`n`]+**B**p1[`n+1`])
* **E**p1[`n+1/2`] = 1/2 (**E**[`n`]+**E**p1[`n+1`])

so the particles can be pushed at `n+1`

* **v**p[`n+1`] with Newton's law using **B**p1[`n+1/2`], **E**p1[`n+1/2`] and **v**[`n`]
* **x**p[`n+1`] with motion eq. using **v**p[`n+1`] and **x**[`n`]

then moments are deposited on the grid

* **V**p[`n+1`] with shape fonction and **v**p[`n+1`]
* Np[`n+1`] with shape fonction and **x**p[`n+1`]

### Predictor-2 :

* **B**p2[`n+1`] with Maxwell-Faraday using **B**[`n`] \& **E**p1[`n+1/2`]
* **J**p2[`n+1`] with Maxwell-Ampère using **B**p2[`n+1`]
* **E**p2[`n+1`] with Ohm's law using **B**p2[`n+1`], Np[`n+1`], **V**p[`n+1`], **J**p2[`n+1`]

and then build **E** \& **B** at `n+1/2`

* **B**p2[`n+1/2`] = 1/2 (**B**[`n`]+**B**p2[`n+1`])
* **E**p2[`n+1/2`] = 1/2 (**E**[`n`]+**E**p2[`n+1`])

### Corrector :

* **B**[`n+1`] with Maxwell-Faraday using **B**[`n`] \& **E**p2[`n+1/2`]
* **J**[`n+1`] with Maxwell-Ampère using **B**[`n+1`]

so the particles can be pushed at `n+1`

* **v**[`n+1`] with Newton's law using **B**p2[`n+1/2`], **E**p2[`n+1/2`] and **v**[`n`]
* **x**[`n+1`] with motion eq. using **v**[`n+1`] and **x**[`n`]

then moments are deposited on the grid

* **V**[`n+1`] with shape fonction and **v**[`n+1`]
* N[`n+1`] with shape fonction and **x**[`n+1`]

and finally get the electric field

* **E**[`n+1`] with Ohm's law using **B**[`n+1`], N[`n+1`], **V**[`n+1`], **J**[`n+1`]
