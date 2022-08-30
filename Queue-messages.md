These are the messages sent back and forth over websockets for a successful prediction when queueing is enabled:

<img width="924" alt="image" src="https://user-images.githubusercontent.com/1778297/187328407-f2791510-39fa-4fca-87aa-efdb76d1cc6b.png">

This is an estimation message example:

```json
{
"msg": "estimation",
"rank": 0,
"queue_size": 1,
"avg_event_process_time": 5.01,
"avg_event_concurrent_process_time": 5.01,
"rank_eta": 5,
"queue_eta": 10
}
```

You can see the Queue endpoints from [here](https://github.com/gradio-app/gradio/blob/d7e5251c5ec5d581d7fdf6d0391f4a783e4f1171/gradio/routes.py#L277-L302), Configuration from [here](https://github.com/gradio-app/gradio/blob/release-new-queue-beta/gradio/blocks.py#L771), Queue logic from [here](https://github.com/gradio-app/gradio/blob/release-new-queue-beta/gradio/event_queue.py)