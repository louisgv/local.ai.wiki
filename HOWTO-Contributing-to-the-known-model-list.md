1. Find a compatible model file (i.e from HuggingFace)
2. Get a reliable download link (HuggingFace with hash ref)

<div style="border-radius=16px; overflow:none;">
<img width="400px" style="border-radius:50%" src="https://github.com/louisgv/local.ai/assets/101004444/de8fc369-d782-4f91-ab18-76380d41d027"/>
</div>

3. Download the model, load it into local.ai and test it out
4. Add the model into a file in `/models`. If the model is of a new family, add a new file and import it accordingly.

![image](https://github.com/louisgv/local.ai/assets/101004444/94461385-f600-4194-bdc9-bbd3bc056fe5)

5. To open the models dir, click the button:

![image](https://github.com/louisgv/local.ai/assets/101004444/2c259c72-9603-45ef-894a-e922f45b909d)

6. Then go to models directory 

![image](https://github.com/louisgv/local.ai/assets/101004444/59c5d07c-2386-4621-989c-7bbb95b1b4a1)

7. Move the downloaded model into the `models` directory:

![image](https://github.com/louisgv/local.ai/assets/101004444/dfc09604-7073-4b5b-a669-653d0c57a2a5)

8. Use the check model feature in local.ai to get its Blake3 and SHA256 hash, then compare the SHA256 with the one on HuggingFace (or whichever checksum the model author provided) to ensure its integrity.

9. Fill out the rest of the models' metadata. All fields are optional, but best to include at least description and license

10. Submit a PR