# Ignition HMI Screens

Practice HMI screens built in Ignition Perspective.

I'm building these views myself. Claude helps with explanations and walks me through new steps when I need it.

My log of learning Ignition Perspective, starting December 2026. Everything runs on a practice gateway on my own PC (Ignition 8.3). Nothing here is from work.

## Views

### December 2026

- Live Value Slider (PumpPractice) – move a slider and a label updates, synced across sessions through a tag

## Log

### Dec 13, 2026

#### Notes and internal thoughts for this section

Opening up my Designer. I need to go into the Project Browser and open up Perspective so we can see the full Perspective page configuration.

We're going to create a new view and title it PumpPractice. Next we're going to do Coordinate for the type, so I can place things wherever. Then for the page URL we're going to do /pump, so it's easy. Then we just create it.

Now we have our /pump, and it's included in the image below.

![New view settings for PumpPractice](per_config_pump.png)

Next, we want to add our slider component. We're going to find the Slider in the Perspective Components and drag it onto the canvas. Then we need a Label so we can view the updated value, so we'll find that in the Perspective Components too and drag it under the slider.

![Slider for PumpPractice](grab_slider.png)

Now we're going to go into the Perspective Property Editor and bind the label's text property to the slider's value, using a property binding.

![Bind for PumpPractice](per_config_pump.png)

Below you can see a video of the label updating as I change the position of the slider.

https://github.com/user-attachments/assets/3f6793b7-a715-4da2-99a4-c91691e17e5d

Next, I need to open the session in two different windows so I can verify that they don't sync. Then I'll fix it with a tag so they do sync, so two different people, like a supervisor and an operator, see the same thing on the screen.

To fix it, I made a memory tag called Pump_Speed and bound the slider's value to it with a bidirectional binding. Now when I move the slider in one window, the other one follows.

https://github.com/user-attachments/assets/b989582b-3adc-43aa-9adf-2e43606414b2
