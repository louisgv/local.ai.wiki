WIP Step-by-step guides on how to do certain things in local.ai

## Setup Development Process

- Setup rust
- Setup nodejs
- Setup corepack
- Setup pnpm

## Testing and Adding a new model

- Find a compatible model file
- Get a reliable download link (HuggingFace with hash ref)
- Download the model, load it into local.ai and test it out
- Add the model into a file in `/models`. If the model is of a new family, add a new file and import it accordingly.
- Use the check model feature in local.ai to get its Blake3 and SHA256 hash, then compare the SHA256 with the one on HuggingFace (or whichever checksum the model author provided) to ensure its integrity.
- Fill out the rest of the models' metadata. All fields are optional, but best to include at least description and license
- Submit a PR
