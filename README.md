# How Does AI See You?

An interactive museum prototype that invites visitors to challenge a facial classification model. Put on a hat, turn your head or change your expression and watch the readings change alongside your live image. Can you make the model think you look ten years older?

**[Watch the prototype demonstration](https://youtu.be/yV7Q7tccj9w)**

## Why we built it

We developed *How Does AI See You?* at the IT University of Copenhagen in response to Medical Museion’s brief for *The AI Will See You Now*, part of the planned exhibition *Let’s Get Personal*.

Personalised medicine uses patterns found across large populations to inform decisions about individual patients. Our installation gives visitors a way to explore one aspect of that process through their own experience. When a small change in appearance shifts a classification, what does that reading really tell you about the person?

## Try it locally

You’ll need a webcam, a browser with WebGL support and an internet connection to load the library and model files. The application runs from a single [index.html](./index.html) file with no build step or API key.

1. Open the project folder in VS Code.
2. Right-click `index.html` and select **Open with Live Server** if you have the Live Server extension installed. Alternatively, run the following command from the project folder with Python 3 and open [localhost:8000](http://localhost:8000).

   ```sh
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

3. Select **Start**, allow camera access and wait for the models to load.
4. Face the camera in even lighting. Try changing one thing at a time, then repeat the experiment to see whether the result holds.

**Camera access:** The application processes video locally in the browser. It does not record or upload webcam frames. **Back to start** clears the readings and pauses analysis, but keeps the camera stream open. Close the tab to release the camera.

## Reading the display

The screen pairs a mirrored webcam view with a panel titled *AI Health Profile*. The title refers to the exhibition theme. The prototype makes no medical predictions.

| Reading | What it shows |
| --- | --- |
| Age | The model’s estimate of age from facial appearance. |
| Gender | A marker based on the model’s confidence in one of two labels, *Male* or *Female*. The scale cannot establish a person’s gender identity. |
| Expression | The highest-scoring of six facial expression categories and its model score. A facial expression alone cannot establish how someone feels. |
| Height | A simulation based on the size and proportions of the detected face on screen. Moving closer to the camera can change the value. |

The prototype uses HTML, CSS and JavaScript with [Human 3.3.6](https://github.com/vladmandic/human) for face detection and analysis. It displays readings for one detected face at a time and smooths successive estimates to make changes easier to follow.

## From the browser to the exhibition floor

At Demo Day, we paired the shared screen with hats, masks and printed experiment cards. One visitor could stand in front of the camera while a friend picked a challenge, suggested a pose or handed them a prop.

Visitors repeatedly tried to influence the readings. Dim lighting also made them fluctuate, which sometimes made it hard to tell whether a prop had made a difference. We saw people experiment, but our observations left open whether they connected those experiments to personalised medicine.

## Team and credits

Created by **Jens Nissen, Ola Nordrum Isachsen, Esra Isabel Kaymak and Nikoline Louise Kluge** for *Designing Aesthetic User Experiences* (KADEAUE1KU), IT University of Copenhagen, Autumn 2026.

The project draws on [Ada Ada Ada’s *in transitu*](https://ada-ada-ada.art/projects/in-transitu) and [Anders Sundnes Løvlie’s work on critical play in museums](https://doi.org/10.48550/arXiv.2606.15565). We used ChatGPT to generate and refine the prototype code based on the team’s design specifications.
