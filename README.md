# Wagon Simulation

[Open v3](https://yurisa98.github.io/wagon-simulation/v3/) · [Open v2](https://yurisa98.github.io/wagon-simulation/v2/) · [Open v1](https://yurisa98.github.io/wagon-simulation/v1/)

Review drafts. Open index.html in any version folder locally or serve the repository root as a static site. v1 lets you load one wagon manually and try model combinations. In v2 and v3, each destination has its own train. v2 estimates wagon use. v3 also computes maximum volume for the rounded model mix and allows repacking.

Length only. A zero end allowance is a test assumption. Verify usable deck length, height, load limits, clearances and securing requirements with the operator.

## v3 source and notices

The application source is inline in v3/index.html. v3 includes [glpk.js 4.0.2 and GLPK source and build files](https://github.com/jvail/glpk.js/tree/v4.0.2) under [GNU GPL v3](v3/COPYING.txt). Obtain the corresponding sources with the submodules using:

    git clone --recursive --branch v4.0.2 https://github.com/jvail/glpk.js.git

Follow upstream Building instructions. In dist/index.js replace "export{$e as default};" with "return $e;" and wrap in "const solver=(()=>{ ... })()();" as in the first script of v3/index.html for offline use.
