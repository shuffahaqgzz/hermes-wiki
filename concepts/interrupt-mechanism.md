---
title: Interrupt Mechanism
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, reliability, fault-tolerance, interrupt]
sources: [run_agent.py, agent/error_classifier.py]
confidence: high

---

# Interrupt Mechanism

Part of [[interrupt-and-fault-tolerance]].

When an Agent is executing long-running tasks, users can interrupt the current operation by sending a new message or pressing Ctrl+C. The interrupt mechanism provides a multi-layered approach to gracefully halt execution.

## Interrupt Flag

The `AIAgent` class maintains an interrupt flag that signals the agent to stop processing:

```python
class AIAgent:
    def __init__(self):
        self._interrupt_requested = False
        self._interrupt_message = None
    
    @property
    def is_interrupted(self) -> bool:
        """Check if an interrupt has been requested"""
        return self._interrupt_requested
    
    def clear_interrupt(self):
        """Clear the interrupt state"""
        self._interrupt_requested = False
        self._interrupt_message = None
```

## Interrupt Propagation to Sub-Agents

When a parent agent is interrupted, the flag propagates to all active child agents:

```python
# Parent agent can interrupt all sub-agents
def _propagate_interrupt(self):
    with self._active_children_lock:
        for child in self._active_children:
            child._interrupt_requested = True
```

## API Call Interruption

Long-running API calls are executed in a background thread so the main loop can detect and respond to interrupts within 300ms:

```python
def _interruptible_api_call(self, api_kwargs: dict):
    """Run API call in a background thread so the main loop can detect interrupts"""
    
    result = {"response": None, "error": None}
    request_client_holder = {"client": None}
    
    def _call():
        try:
            if self.api_mode == "codex_responses":
                request_client_holder["client"] = self._create_request_openai_client(...)
                result["response"] = self._run_codex_stream(...)
            elif self.api_mode == "anthropic_messages":
                result["response"] = self._anthropic_messages_create(api_kwargs)
            else:
                request_client_holder["client"] = self._create_request_openai_client(...)
                result["response"] = request_client_holder["client"].chat.completions.create(**api_kwargs)
        except Exception as e:
            result["error"] = e
        finally:
            # Clean up request client
            request_client = request_client_holder.get("client")
            if request_client is not None:
                self._close_request_openai_client(request_client, reason="request_complete")
    
    t = threading.Thread(target=_call, daemon=True)
    t.start()
    
    while t.is_alive():
        t.join(timeout=0.3)  # Check for interrupts every 300ms
        if self._interrupt_requested:
            # Force close in-progress HTTP connections
            try:
                if self.api_mode == "anthropic_messages":
                    self._anthropic_client.close()
                    self._anthropic_client = build_anthropic_client(...)
                else:
                    request_client = request_client_holder.get("client")
                    if request_client is not None:
                        self._close_request_openai_client(request_client, reason="interrupt_abort")
            except Exception:
                pass
            raise InterruptedError("Agent interrupted during API call")
    
    if result["error"] is not None:
        raise result["error"]
    return result["response"]
```

## Main Loop Interrupt Check

The main agent loop checks for interrupts on every iteration:

```python
while api_call_count < self.max_iterations and self.iteration_budget.remaining > 0:
    # Check for interrupt requests
    if self._interrupt_requested:
        interrupted = True
        if not self.quiet_mode:
            self._safe_print("⚠️ Interrupted by user")
        break
    
    # ... normal processing
```

## Streaming API Call Interruption

Streaming responses also support interrupts, stopping the stream mid-flight:

```python
def _interruptible_streaming_api_call(self, api_kwargs: dict, ...):
    """Streaming variant with real-time token delivery support"""
    
    for chunk in stream:
        if self._interrupt_requested:
            break  # Stop receiving stream
        
        # ... process chunk
    
    # Cleanup
    if self._interrupt_requested:
        raise InterruptedError("Agent interrupted during streaming")
```

## See Also

- [[fault-tolerance-mechanisms]] — Credential pool rotation, fallback models, and error classification
- [[gateway-auto-resume]] — Auto-continue after gateway restart
- [[multi-agent-architecture]] — Sub-agent interrupt propagation and budget isolation
- [[agent-loop-and-prompt-assembly]] — AIAgent interrupt flag and main loop
- [[credential-pool-and-isolation]] — Credential pool and rotation mechanism
