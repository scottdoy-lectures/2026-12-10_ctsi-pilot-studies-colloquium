# CTSI Research Colloquium 2026: Federated Learning

You can render these slides by running:

```
quarto render
```

... in the project directory.

To render to PDF, the easiest and most reliable way to do so is through decktape and using their docker image:

```
docker run --rm -t -v `pwd`:/slides -v $(pwd):/home/user astefanutti/decktape --screenshots-size 1920x1080 /home/user/slides.html slides.pdf
```

