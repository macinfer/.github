# MacInfer

MacInfer runs large mixture-of-experts language models on Apple silicon Macs. A mixture-of-experts model uses only a few of its expert subnetworks for each token. MacInfer keeps the experts that the model uses most in RAM. It reads the other experts from the SSD, so a model can be larger than the RAM of the Mac. It uses the official checkpoint weights without re-quantization (conversion to a smaller number format).

On a MacBook Pro with 24 GB of RAM, MacInfer runs DeepSeek-V4-Flash at 7.7 tokens per second. That model has 284B parameters and 156 GB of weights. The speed is for exact routing, which picks the same experts as the reference model. Every number on the project page comes from a dated measurement in the [decision records](https://github.com/macinfer/macinfer/tree/main/docs/adr).

```bash
brew install macinfer/tap/macinfer
```

- [macinfer/macinfer](https://github.com/macinfer/macinfer): the engine (C++23 and Metal 4), the command line and the local Anthropic Messages API server
- [macinfer/homebrew-tap](https://github.com/macinfer/homebrew-tap): the Homebrew formula
- [Project page](https://macinfer.github.io/macinfer/): sizing calculator and measured results
- [Discussions](https://github.com/macinfer/macinfer/discussions): questions and benchmark results from your Mac
