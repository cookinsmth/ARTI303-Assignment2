# Lab Assignment 2: Words and Pixels

**Course:** ARTI 303 - Programming for AI
**Section:** AI01

## Team members

- Farah Saeed Mohammed
- Fatim Mohammed Alshabib
- Mayar Mazin Abbas
- Lama Raied Alghamdi
- Hala Sattam Alshammari

## About the assignment

AI models cannot read text or look at photos the way people do. The data has to be prepared first. In this assignment we practise that step on two kinds of data:

1. **Words:** cleaning a short review and counting its most common words.
2. **Pixels:** turning a photo into an array of numbers that a model can use.

## Files

| File | Description |
|---|---|
| `Assignment2.ipynb` | The completed notebook with our code and outputs |
| `my_photo.jpg` | The photo used in Question 2 |
| `README.md` | This description of the project |

## Question 1: Words

The input is a three-sentence review of the IAU library.

| Function | What it does |
|---|---|
| `clean_tokens(text)` | Changes the text to lowercase, keeps only letters, and returns a list of words |
| `remove_stop_words(tokens)` | Removes very common words such as "the", "is" and "and" |
| `top_words(tokens, n)` | Returns the `n` most common words with their counts |

**Results**

| Measure | Value |
|---|---|
| Words before removing stop words | 36 |
| Words after removing stop words | 28 |
| Top 3 words | `iau` (1), `library` (1), `calm` (1) |

Removing the stop words took out 8 words. Every remaining top word appears once, so the top 3 are simply the first three in the review.

## Question 2: Pixels

| Function | What it does |
|---|---|
| `load_rgb(path)` | Opens the image and converts it to RGB |
| `to_model_input(img, size)` | Resizes the image to `size` x `size`, converts it to a `float32` array, and divides by 255 |

**Results**

| Measure | Value |
|---|---|
| Original size (width, height) | 900 x 1200 |
| Model input shape | (224, 224, 3) |
| Data type | `float32` |
| Smallest / largest value | 0.0 / 0.906 |
| Average colour (R, G, B) | 0.606, 0.472, 0.362 |

The shape (224, 224, 3) means 224 rows, 224 columns and 3 colour channels. Dividing by 255 puts every value between 0 and 1. Red has the highest average, which matches the warm colours in the photo.

## How to run

1. Download this repository and keep `my_photo.jpg` in the same folder as the notebook.
2. Activate the course environment (`.venv`). If any libraries are missing, install them:

   ```
   pip install numpy pillow matplotlib ipykernel
   ```

3. Open `Assignment2.ipynb` in VS Code and select the `.venv` kernel.
4. Click **Restart**, then **Run All**.

## Tools used

- Python and Jupyter Notebook
- `re` and `collections.Counter` for text processing
- Pillow for opening and resizing the image
- NumPy for the image array
- Matplotlib for displaying the images
