<!-- Dr. Denys Dutykh (WaterWaveLab, https://waterwavelab.org) -->

# WaterWaveRegistry

WaterWaveLab keeps its own Julia registry. Open Julia 1.10 or later in the project where you want the libraries. Press `]` to enter package mode and add both registries once per depot.

```text
registry add General https://github.com/WaterWaveLab/WaterWaveRegistry.git
add WaterWaveBase
```

General supplies external dependencies such as `FFTW`. Press Backspace at the empty package prompt to return to Julia.

For a script, use the same project and run the lines below.

```julia
using Pkg
Pkg.Registry.add("General")
Pkg.Registry.add(Pkg.RegistrySpec(
    url = "https://github.com/WaterWaveLab/WaterWaveRegistry.git"))
Pkg.add("WaterWaveBase")
```

If Julia finds the same name twice, select the package by UUID. In package mode enter `add WaterWaveBase=afd7bf03-9ec5-4f70-bbf0-93a12d007ba5` to install WaterWaveBase alone. In a script replace the last call above with the explicit specification below.

```julia
Pkg.add(Pkg.PackageSpec(name = "WaterWaveBase",
                        uuid = "afd7bf03-9ec5-4f70-bbf0-93a12d007ba5"))
```

| Library | UUID |
| --- | --- |
| [WaterWaveBase](https://github.com/WaterWaveLab/WaterWaveBase.jl) | `afd7bf03-9ec5-4f70-bbf0-93a12d007ba5` |
| [WaterWaveTestSuite](https://github.com/WaterWaveLab/WaterWaveTestSuite.jl) | `a9ddfc89-8379-4b0a-b837-3f8d1184d7ea` |
| [WaveTimeSteppers](https://github.com/WaterWaveLab/WaveTimeSteppers.jl) | `e71bfc26-e85f-4b0d-938c-f5d036c101d7` |
| [WaterWaveBenchmarks](https://github.com/WaterWaveLab/WaterWaveBenchmarks.jl) | `353f8271-4301-45a6-b50a-29583dde0af5` |
| [ApproximatingSplines](https://github.com/WaterWaveLab/ApproximatingSplines.jl) | `83528a95-dff6-451a-bc93-9b8c749db4fe` |
| [WaveTurbulence](https://github.com/WaterWaveLab/WaveTurbulence.jl) | `91250859-2822-40df-b84d-97bc48161d2b` |
| [WaveEnvelopes](https://github.com/WaterWaveLab/WaveEnvelopes.jl) | `a0308b35-836b-4027-8b8a-1973adc92b87` |
| [HighOrderSpectral](https://github.com/WaterWaveLab/HighOrderSpectral.jl) | `f40e2b34-6321-4497-9706-ddba9c3c8b68` |
| [WaveContinuation](https://github.com/WaterWaveLab/WaveContinuation.jl) | `0594c88b-798d-4a06-8836-c31d5322f5b1` |
| [ClamondGrue](https://github.com/WaterWaveLab/ClamondGrue.jl) | `630d4e9e-f302-4567-8914-e453befcafca` |
| [ConformalWaterWaves](https://github.com/WaterWaveLab/ConformalWaterWaves.jl) | `409c2684-606d-4919-8aa8-6a61e44d539b` |
| [DispersiveWaterWaves](https://github.com/WaterWaveLab/DispersiveWaterWaves.jl) | `e3b1a304-c351-46a3-820e-a3ae6bc1d6b1` |
| [Babenko](https://github.com/WaterWaveLab/Babenko.jl) | `917e140c-f59e-4cb1-9590-bef54f24140d` |
| [SteadyWaterWaves](https://github.com/WaterWaveLab/SteadyWaterWaves.jl) | `b7cfd742-2396-469f-947f-f2408c495fe4` |
| [WaveOrbits](https://github.com/WaterWaveLab/WaveOrbits.jl) | `d9bff23f-11a3-4717-ad97-90bf50a1a1d1` |
| [WaveStability](https://github.com/WaterWaveLab/WaveStability.jl) | `a4e8d5ec-037c-44a6-8e5e-3f5ad7943327` |
| [InternalWaveKinematics](https://github.com/WaterWaveLab/InternalWaveKinematics.jl) | `91fb29ea-e4cc-4db8-98cd-1cad12674892` |
| [TsunamiSources](https://github.com/WaterWaveLab/TsunamiSources.jl) | `79c79c56-70f1-4337-b997-7d4c53d4b5ca` |
| [VariationalWaves](https://github.com/WaterWaveLab/VariationalWaves.jl) | `13948036-f196-46b1-95ca-62c3b92163b0` |
| [MaslovEvans](https://github.com/WaterWaveLab/MaslovEvans.jl) | `acb301f4-cfaa-4f82-8a90-461e17903e41` |
| [WaveStatistics](https://github.com/WaterWaveLab/WaveStatistics.jl) | `ea711254-d544-4924-b4c4-cc90f027a498` |
| [WaveBifurcations](https://github.com/WaterWaveLab/WaveBifurcations.jl) | `c530e4a4-9205-4667-91b3-2e0640099d86` |
| [ContinuationManifolds](https://github.com/WaterWaveLab/ContinuationManifolds.jl) | `84ed5d8c-1676-4f0e-9c1e-c9d9add84c07` |
| [UnstablePeriodicOrbits](https://github.com/WaterWaveLab/UnstablePeriodicOrbits.jl) | `4586b77f-49ff-41f4-a090-8a0018f4a35f` |
| [SolitonGases](https://github.com/WaterWaveLab/SolitonGases.jl) | `335a3a37-9b7f-48d1-a991-bcbf2dde6dc4` |
| [LyapunovDynamics](https://github.com/WaterWaveLab/LyapunovDynamics.jl) | `f143b319-3fb9-4a69-b50e-08520b1b299e` |
| [DispersiveHydrodynamics](https://github.com/WaterWaveLab/DispersiveHydrodynamics.jl) | `06349253-c088-42fb-8f49-580eb5ccc182` |
| [WaveRunup](https://github.com/WaterWaveLab/WaveRunup.jl) | `b5b66fa1-3ec9-46ef-b837-1818108c6acd` |
| [WaterWaveBEM](https://github.com/WaterWaveLab/WaterWaveBEM.jl) | `1806ba37-bdf5-4831-8821-c685ac6faf0e` |
| [SphericalWaterWaves](https://github.com/WaterWaveLab/SphericalWaterWaves.jl) | `f34ff809-c6d0-484e-b2ac-14dc0ec497a1` |
| [WaterWaveOptics](https://github.com/WaterWaveLab/WaterWaveOptics.jl) | `f101981f-2a32-4d37-9dd9-dfe4b8c278cb` |
| [HarbourWaves](https://github.com/WaterWaveLab/HarbourWaves.jl) | `ceb99b57-f461-45c2-8337-b9085d4350ef` |
| [ShipWaves](https://github.com/WaterWaveLab/ShipWaves.jl) | `99789ca0-e7d8-48c8-9726-ac3a29e13746` |
| [WaveAction](https://github.com/WaterWaveLab/WaveAction.jl) | `d965a1c9-e796-41d7-9521-aad8af4e3e3d` |
| [WaveUncertainty](https://github.com/WaterWaveLab/WaveUncertainty.jl) | `a288dcc3-00aa-49f4-9d5f-150bb4d31fe2` |
| [TsunamiHazard](https://github.com/WaterWaveLab/TsunamiHazard.jl) | `1ffe1639-acb6-4557-b0be-e1677a868af7` |
| [WaveKinetics](https://github.com/WaterWaveLab/WaveKinetics.jl) | `498bfcda-b151-4d2d-928a-9984fe5ca205` |
| [WaveInversion](https://github.com/WaterWaveLab/WaveInversion.jl) | `b951dc00-62ec-4eac-a543-afd0bfb47d1b` |

Use `Pkg.update()` to take compatible updates. Preserve both `Project.toml` and `Manifest.toml` to reproduce an earlier calculation. Add the two registries and run `Pkg.instantiate()` in that project.
