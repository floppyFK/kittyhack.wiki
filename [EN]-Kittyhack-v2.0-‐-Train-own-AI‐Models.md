Starting with version 2.0, you can **train your own AI model** that is tailored exactly to your cat – and its prey!

| **Generic Kittyflap Model (up to Kittyhack v1.5.3)**                                                        | **Custom Model from Kittyhack v2.0**                                                                      |
|-------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| <img src="https://github.com/user-attachments/assets/9d3ec481-6dc6-44c2-91ec-aaf8f799fe72" width="400px">   | <img src="https://github.com/user-attachments/assets/80fa0f48-9831-41e3-9631-eeb73e4205fd" width="400px"> |

---

## Contents

- [What's new in version 2.0?](#whats-new-in-version-20)
- [Preparations for updating from v1.x](#preparations-for-updating-from-v1x)
- [Performing the update](#performing-the-update)
- [Installing Label Studio](#installing-label-studio)
- [Preparing images](#preparing-images)
- [Using Label Studio](#using-label-studio)
- [The Importance of Negative Samples](#the-importance-of-negative-samples)
- [Generating a new AI model](#generating-a-new-ai-model)
- [Applying the new AI model](#applying-the-new-ai-model)
- [Retraining and improving the AI model](#retraining-and-improving-the-ai-model)

---

## What's new in version 2.0?

Kittyhack v2.0 gives you the ability to **train your own AI detection model**.  
This means: The cat flap can not only recognize your own cat better,  
but also distinguish much more reliably whether it is bringing in **prey**.

This significantly **improves detection accuracy** compared to the previous generic models,  
which in practice – if at all – only worked to a limited extent.

> ⚠️ **Important:** The flap **does not learn by itself**!  
> You need to collect images and label them yourself. This guide explains how to do that.

---

## Preparations for updating from v1.x

Please note the following points when updating to version 2.0:

- About **250 MB** of data must be downloaded from the internet
- The installation requires about **1 GB** of additional storage space  
  → So check beforehand if there is enough space and delete old images if necessary
- The installation takes **10–15 minutes**
- The update should preferably be performed via **SSH**.  
  (It also works via the web interface, but without a visible progress bar)

---

## Performing the update

1. **Establish SSH access**  
   Open a terminal (on Windows, for example, with `[WIN]` + `[R]`, then enter `cmd`) and connect to the Kittyflap with the following command:
   ```bash
   ssh pi@<IP-address-of-your-Kittyflap>
   ```
   Username: `pi`  
   Default password: `kittyflap`  
   **NOTE:** You must enter the password *blindly*, as no characters are displayed while typing.

2. **Run the setup script**
   ```bash
   sudo curl -sSL https://raw.githubusercontent.com/floppyFK/kittyhack/main/setup/kittyhack-setup.sh -o /tmp/kittyhack-setup.sh && \
   sudo chmod +x /tmp/kittyhack-setup.sh && \
   sudo /tmp/kittyhack-setup.sh en && \
   sudo rm /tmp/kittyhack-setup.sh
   ```
3. **Start the update**
   Then select option 3 – *Update to the latest version of Kittyhack*.  
   The process takes about 10–15 minutes.

---

## Installing Label Studio

After updating to Kittyhack v2.0, you still need to **install Label Studio**. This tool is used to prepare the images from your cat flap for training the AI model.

### Option 1: Directly on the Kittyflap

1. Click the **"Install Label Studio"** button in the **"AI Training"** tab.
2. The installation starts automatically and takes a few minutes. During this time, a **"Connection Lost"** message may appear – this is normal. Please just wait.
3. After successful installation, the page will automatically reload in your browser.
4. Label Studio can then be started directly via the Kittyhack web interface.

### Option 2: On a PC or laptop

If you want to save space on your Kittyflap, you can also install Label Studio locally on a PC or laptop.  
Instructions can be found here: [Install Label Studio](https://labelstud.io/guide/install.html)

---

## Preparing images

To train the AI model effectively, you need to provide suitable images:

- **At least 100 good images** of your cat – with **and without prey**
- Ideally under different lighting conditions, times of day, and weather conditions
- The cat and any prey it brings should be **clearly visible**
- **Do not use** images where your cat is blurry or the prey is hard to make out!
- Training also works with fewer images (e.g. 50) – but the model will not be optimal
- You can add new images at any time and retrain the model
- The more **well-labeled images**, the better the **accuracy**

> 📌 If you haven't collected any images yet, it's best to start now!  
> For each saved event, you can download the associated images using the download button:  
> ![img](https://github.com/user-attachments/assets/5a9393fe-4182-42e7-be29-682bd5b2b574)

---

## Using Label Studio

Once Label Studio is installed:

1. Click **"Start Label Studio"** in the **"AI Training"** tab
2. The first start may take a few minutes – please be patient
3. You can then open Label Studio via a button in the new browser tab (or at: http://ip-of-your-kittyflap:8080 ) 
4. First, create a user account. The email address can be made up – but it's recommended to use your real address, as it's easier to remember (you'll need it to log in next time)  
   ![img](https://github.com/user-attachments/assets/d668d6d4-e713-4639-be54-a5094b34e511)
5. Create a new project, e.g. named `Kittyhack`  
6. In the **"Labeling Setup"** tab, select the type **"Object Detection with Bounding Boxes"**  
7. Remove the example labels `Airplane` and `Car` using the red **"X"**  
8. **Most important step:**  
   Add your own labels – one for prey and one for each of your cats:  
   - ❗ The label for prey **must** be `Beute` or alternatively `Prey` – otherwise detection will not work later!
   - ❗ For your cat, you **must** use **exactly** the same name as you assigned in the Kittyhack web interface, otherwise no events will be logged later!
   - The labels will later be displayed in the analyzed camera images exactly as you write them here
   - Enter each label on a separate line  
   - Add the prepared labels by clicking **"Add"**
   - Optionally: Assign unique colors for better distinction when labeling
9. Click **"Save"** to create the project  
   ![img](https://github.com/user-attachments/assets/2adbccbe-2851-49cc-89f2-c3763644186c)
10. Go to **"Go to Import"**, drag and drop your images, and click **"Import"** in the top right
    - Upload a maximum of 100 images at a time – otherwise errors may occur!
11. Start labeling via the **"Label All Tasks"** button or open individual images
    - Select the appropriate label by clicking or pressing a key (e.g. `1` or `2`)
    - Start with the prey, then the cat – otherwise the larger cat frame may get in the way
    - If there is no prey in the image: simply leave out the corresponding label  
    ![img](https://github.com/user-attachments/assets/2fba1cad-fa08-480a-a4c1-04941e799e27)
12. After labeling: In the project, go to **"Export"** and select the type `YOLO with Images`  
    ![img](https://github.com/user-attachments/assets/d869bcd4-2af2-49aa-9081-0215956be6ce)
13. If Label Studio was running on the Kittyflap: Stop it via the **"AI Training"** tab to save resources

---

## The Importance of Negative Samples

To train an effective AI model, it is crucial to include **negative samples** in your dataset.  
**Negative samples** are images where **none of your objects of interest** (neither your cat nor prey) appear.

**Why are negative samples important?**  
Including negative samples helps the AI learn to distinguish between relevant objects (your cat and prey) and the background or other irrelevant content.  
Ideally, **about 50% of your dataset should be negative samples**. This teaches the model what is "normal" and should be ignored.

It is very helpful to include images with typical other objects or people that may appear in the camera’s field of view.  
It is also helpful to include images with other animals or objects that might appear in your environment (e.g., birds, dogs, toys), but **should not be detected** as your cat or prey. Just make sure, that you do **not** label them!  
> ⚠️ **The only labels that may exist in your model are the `prey` label and the label(s) for your cat(s)!**

**How to label negative samples in Label Studio:**  
- For negative samples (images without your cat or prey), **do not draw any bounding boxes**.
- However, you must still process these images in Label Studio by clicking the **"Submit"** button.  
  If you skip this step, these images will **not** be included in the exported dataset and your model will not learn from them.

> 📌 **Tip:**  
> Always make sure to include and properly process negative samples. This will significantly improve your model's accuracy and reduce false detections. Whenever you notice a false detection in your current model, add these images to your dataset and retrain the model, so it can better distinguish between desired objects and irrelevant content in the future.

---

## Generating a new AI model

Back in the Kittyhack web interface:  
Go to the **"AI Training"** tab and select under **"Model Training"** the ZIP file you exported from Label Studio.

- Give the model a name – e.g. *"First Attempt"* – so you can recognize it later
- Optional: Enter your email address to receive a notification when training is complete  
  ![img](https://github.com/user-attachments/assets/fe83f982-614e-4a9f-aa8c-048c3351ad3e)

---

## Applying the new AI model

After training is complete, your model will automatically be available in the **"Object Detection Model Version"** dropdown menu in the **"Configuration"** tab.

- Select your new model and save the configuration  
  ![img](https://github.com/user-attachments/assets/76ba6ae7-2ad2-4d92-97d5-babcb1035c38)
- Restart the cat flap via the **"System"** tab to activate the model  
  ![img](https://github.com/user-attachments/assets/3e56fa49-ef0b-4fa3-be73-8425cf8d3924)

#### DONE! 🥳

---

## Retraining and improving the AI model

You can improve your model at any time:

1. Reopen your project in Label Studio
2. Import new images
3. Label them as before
4. Export again as `YOLO with Images`
5. Upload the new dataset in the Kittyhack web interface and start training again
6. After training is complete, another model will be available under **"Object Detection Model Version"** in the **"Configuration"** tab

---