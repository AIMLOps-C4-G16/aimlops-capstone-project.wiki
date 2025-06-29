## Possible prototypes

- Image captioning from Google Cloud ([link](https://www.cloudskillsboost.google/course_templates/542))
- Microsoft Image Captioning (link)
- Huggingface (link)
- Text to Image Search using standard Open AI CLIP Model + FAISS vector store ([link](https://medium.com/aimonks/semantic-search-hands-on-text-to-image-search-using-clip-and-faiss-c1d387f66d00)) ([link](https://medium.com/data-science/building-an-image-similarity-search-engine-with-faiss-and-clip-2211126d08fa))


## Architectures

- YOLOv3 encoder + Llama 2 decoder
- finetune existing VLM eg. Llama 3.2 vision instruct
- Frontend+integrate with chainlit? (possibly choose 10 images from google, display them, get the prediction from our backend, display captions, accept a thumbs up/down feedback from user? If thumbs down, accept alternate caption and add image+caption to folder in S3 bucket, this will be part of next re-training data?)
- Monitoring (Prometheus/Grafana?) (**Mahesh Shinde**)
- Test Framework

## Deliverables
1. Slides
2. Project Report
3. Architecture Diagram
4. Demo, Code
5. Tests
6. Observability (**Mahesh Shinde**)
7. Single diagram showing the project and result (if possible like a jamboard)

## Discussion points with team+mentor
1. Realtime images
2. User feedback
3. Retraining with fresh data
4. While evaluating the model, do we consider all 5 captions per image (considering we used just 1 for training)
5. Where will the images be stored? S3 bucket?

## Meeting Minutes
### Capstone Session 0
* Gemini 2, 2.50 Flash-lite
* Chainlit+LangChain, Streamlit (UI + user session management + message history)
* Unsloth (finetuning)
* AWS free tier + S3 bucket + MLFlow

### Capstone Session 1
* Google veo 0
* OpenAI o3 pro
* (pls add missing points)

### Capstone Session 2
* CLIP discussion Wednesday (**Collins, Sindhu**)
* Dataset (**Rupesh, Deepa**, **Zafar**)
* UI (**Deepa, Eshwar**, pls add)