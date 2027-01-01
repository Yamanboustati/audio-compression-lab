# Audio Compression Lab (AudioLab Pro)

A Windows desktop app for exploring **waveform audio compression**. Load an audio file, optionally resample or reduce its bit depth, compress it with one of four coders, inspect compression ratio and signal-to-noise ratio, then decompress, play and export the result.

Built with **.NET 10 WPF** (MVVM via `CommunityToolkit.Mvvm`), **NAudio** for decoding/playback and **LiveCharts2** for live charts.

## Features

- **Drag & drop or browse** audio files (WAV, MP3, FLAC, M4A)
- **File metadata** panel: duration, sample rate, channels, bit rate, encoding, file size
- **Pre-processing options**
  - target sample rate (resampling)
  - quantization bits: 4, 8, 16, 24 or 32 (values below 32 reduce the bit depth before compression)
- **Four compression algorithms** with editable parameters:

| Algorithm | How it works | Parameters |
|---|---|---|
| **Delta Modulation** | emits one bit per sample: step up or down from a running estimate | Step Size |
| **Adaptive Delta Modulation (ADM)** | like delta modulation, but the step grows or shrinks when consecutive bits repeat | Min Step, Max Step, Multiplier |
| **DPCM** | stores the 16-bit difference between consecutive samples | none |
| **Nonlinear Quantization (μ-law)** | logarithmic companding of each sample to 8 bits | Mu Constant (default 255) |

- **Progress and cancellation** while compressing
- **Result panel**: algorithm, parameters, SNR (dB), savings %, input/output size, latency and compression ratio
- **Live charts**: compression ratio (%) and processing speed over successive runs
- **Playback & export**: play the original or processed audio, stop, export the processed audio as WAV
- **Decompress** a compressed buffer and compare it against what was fed to the encoder (SNR is computed on that pair)

## Getting started

Requirements: Windows 10/11 and the **.NET 10 SDK**.

```bash
git clone https://github.com/Yamanboustati/audio-compression-lab.git
cd audio-compression-lab
dotnet run
```

Or open `AudioLabProject.csproj` in Visual Studio 2022+ / JetBrains Rider and run it.

Typical flow: drop an audio file → pick an algorithm and adjust its parameters (and optionally the target rate / bits) → **Compress** → **Decompress** → play original vs processed → **Export WAV**.

## How the pipeline works

1. `AudioService` decodes the file into floating-point PCM samples with NAudio and reads the stream metadata.
2. If requested, samples are resampled (`Resample`) and their bit depth is reduced (`ReduceBitDepth`).
3. The selected `ICompressionAlgorithm` encodes the samples to bytes.
4. Results are measured: compressed size, savings %, processing time, and SNR between the encoder input and the decompressed samples.
5. The buffer can be decompressed, played back or saved as a WAV file.

## Project structure

```text
AudioLabProject.csproj
MainWindow.xaml / .xaml.cs     glass-style WPF UI (drag & drop, charts, transport)
ViewModels/MainViewModel.cs    MVVM state and commands (load, compress, decompress, play, save)
Models/AudioModels.cs          AudioMetadata, CompressionResult
Services/AudioService.cs       decoding, metadata, resampling, bit-depth reduction, playback, WAV export
Algorithms/                    ICompressionAlgorithm + the four coders
  DeltaModulationAlgorithm.cs
  AdmAlgorithm.cs
  DpcmAlgorithm.cs
  NonlinearQuantizationAlgorithm.cs
Converters/                    XAML value converters
```
