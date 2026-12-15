<!-- SPDX-License-Identifier: MIT -->

# stories260K

`stories260K.gguf` (sha256
5a9d168bd9d9e29302e0d604e9a4c97184057ad87661cd7e7cc4318fdeba6d9c) is
Andrej Karpathy's stories260K, a Llama 2 architecture model of 292,800 F32
parameters (5 layers, width 64, 8 attention heads, 4 key-value heads, a
512-token vocabulary, 512-token context) trained on the TinyStories dataset
for llama2.c. It is MIT-licensed, as the karpathy/tinyllamas repository
declares.

It was converted here from that repository's originals with this commit's
own converter (llama.cpp's examples/convert-llama2c-to-ggml, built from the
same upstream commit):

    llama-convert-llama2c-to-ggml --copy-vocab-from-model tok512.bin \
        --llama2c-model stories260K.bin --llama2c-output-model stories260K.gguf

from https://huggingface.co/karpathy/tinyllamas/tree/main/stories260K:

    b0a507e7ad0f626624f17112325e66691f9076d622e1d3274d103d00299f2696  stories260K.bin
    037cb335abb25d1fa9e8ecae30ed2a3a8ace9302862ebcdc05d51a6bbb10c312  tok512.bin

The converter writes `llama.context_length` as its own default, 128, not
the checkpoint's `seq_len`; that one u32 was then set to 512, the `seq_len`
in stories260K.bin's header, so that the 256-token windows fl_llama trains
on are within the model's context.

ggml-org's copy (huggingface.co/ggml-org/models, tinyllamas/stories260K.gguf,
sha256 270cba1bd5109f42d03350f60406024560464db173c0e387d91f0426d3bd256d)
has the same tensors byte for byte; the two files differ only in
`llama.context_length` (2048 there, 512 here).
