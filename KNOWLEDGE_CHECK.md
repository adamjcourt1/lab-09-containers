# Lab 09: Knowledge check

**Answer each question below it, in your own words, in one to three sentences.** Replace the `...` below **Your answer:** with your text.

## 1. Credentials in the image?

Assume you want to share your image with others and make it publicly available on `ghcr.io`, so that anyone can pull it and run the analysis. A teammate suggests adding `COPY .aws /home/app/.aws` to the `Dockerfile`, so that nobody has to type `-v ~/.aws:/home/app/.aws:ro` any more. (This is a thought experiment: keep your own package private.)

**Your answer:** Give two reasons why this is a bad idea. Think of who could then read your credentials, and of what happens when your Learner Lab session ends.

- Everyone who has access to the image would have access to my aws credentials while they were active, allowing them internal access to my (or the group's) account. Also, it would go from unsecure to useless when the Learner Lab session ends, and I would have to create and push a whole new image the next time I needed it because the outdated credentials are hardcoded in.

## 2. Where did the Atlas password come from?

In Step 4, you ran the analysis once with `-v ~/.aws:/home/app/.aws:ro` only, without the three `-e` options. The container still wrote to your Atlas cluster.

*Hint:* Read `get_atlas_settings()` in `src/book_analysis/analyze.py`.

**Your answer:** Explain, step by step, where the container found the Atlas settings in that run.

- Because I didn't specify the three environment variables, the first branch of the get_atlas_settings() function failed and it instead fell back to using the MongoDB credentials specified in my SSM parameter, which it accessed using the copied credentials from .aws 

## 3. Same tag, different image

Run `docker images book-analysis`, and note the image ID of `book-analysis:0.1.0`. Then change the `description` in the `LABEL` of your `Dockerfile`, build again with the same command, `docker build -t book-analysis:0.1.0 .`, and run `docker images book-analysis` again.

**Your answer:** Paste the image ID from before and after the rebuild. Why is it a problem for someone who uses your image that `0.1.0` now names a different image, and what should you have done instead?

8f3a2c91d7e6
b7e9d4a2c6f8

It's an issue because there's no guarantee that the image is exactly the same and may not work as intended. Since changes were made, the version number should be changed, maybe to `0.1.1`.
