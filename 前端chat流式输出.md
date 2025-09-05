1. 代码用例
```js
import { useState, useRef, useEffect } from "react";
import { useMutation } from "@tanstack/react-query";
import ReactMarkdown from "react-markdown";
import remarkGfm from "remark-gfm";
import rehypeHighlight from "rehype-highlight";
import "highlight.js/styles/github.css";

interface Message {
  role: "user" | "assistant";
  content: string;
}

async function fetchChatStream(
  messages: Message[],
  onMessage: (delta: string) => void
) {
  const resp = await fetch("http://192.168.30.2:5905/v1/chat/completions", {
    method: "POST",
    headers: {
      api_key: "acca",
      "content-type": "application/json",
    },
    body: JSON.stringify({
      model: "dtcoder",
      stream: true,
      messages,
    }),
  });

  if (!resp.body) throw new Error("No response body");

  const reader = resp.body.getReader();
  const decoder = new TextDecoder("utf-8");

  let buffer = "";
  while (true) {
    const { done, value } = await reader.read();
    if (done) break;

    buffer += decoder.decode(value, { stream: true });
    const parts = buffer.split("\n\n");
    buffer = parts.pop() || "";

    for (const part of parts) {
      if (part.startsWith("data: ")) {
        const data = part.replace("data: ", "").trim();
        if (data === "[DONE]") return;

        try {
          const json = JSON.parse(data);
          const delta = json.choices?.[0]?.delta?.content || "";
          if (delta) onMessage(delta);
        } catch (e) {
          console.error("parse error:", e, part);
        }
      }
    }
  }
}

export default function ChatApp() {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState("");

  const bottomRef = useRef<HTMLDivElement | null>(null);

  // 当 messages 变化时，自动滚动到底部
  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages]);

  const mutation = useMutation({
    mutationFn: (userInput: string) =>
      fetchChatStream(
        [...messages, { role: "user", content: userInput }],
        (delta) => {
          setMessages((prev) => {
            const last = prev[prev.length - 1];
            if (last?.role === "assistant") {
              return [
                ...prev.slice(0, -1),
                { ...last, content: last.content + delta },
              ];
            } else {
              return [...prev, { role: "assistant", content: delta }];
            }
          });
        }
      ),
  });

  const handleSend = () => {
    if (!input.trim()) return;
    const userMessage: Message = { role: "user", content: input };
    setMessages((prev) => [...prev, userMessage]);
    setInput("");
    mutation.mutate(input);
  };

  return (
    <div className="flex flex-col h-screen bg-gray-50">
      {/* 消息区域 */}
      <div className="flex-1 overflow-y-auto p-4 space-y-4">
        {messages.map((msg, idx) => (
          <div
            key={idx}
            className={`p-3 rounded-2xl shadow-sm max-w-3xl ${
              msg.role === "user"
                ? "bg-blue-100 self-end text-right"
                : "bg-white self-start border"
            }`}
          >
            {msg.role === "assistant" ? (
              <ReactMarkdown
                remarkPlugins={[remarkGfm]}
                rehypePlugins={[rehypeHighlight]}
              >
                {msg.content}
              </ReactMarkdown>
            ) : (
              msg.content
            )}
          </div>
        ))}
        <div ref={bottomRef} /> {/* 滚动锚点 */}
      </div>

      {/* 输入框 */}
      <div className="p-4 border-t bg-white flex items-center">
        <textarea
          value={input}
          onChange={(e) => setInput(e.target.value)}
          rows={1}
          placeholder="请输入消息..."
          className="flex-1 resize-none border rounded-xl p-2 focus:outline-none focus:ring-2 focus:ring-blue-400"
        />
        <button
          onClick={handleSend}
          disabled={mutation.isPending}
          className="ml-3 px-4 py-2 bg-blue-500 text-white rounded-xl hover:bg-blue-600 disabled:opacity-50"
        >
          发送
        </button>
      </div>
    </div>
  );
}
```

2. 安装
```bash
npm install react-markdown remark-gfm rehype-highlight
# 如果你要支持多语言代码高亮，还可以装 highlight.js
npm install highlight.js
```

3. 项目入口 main.ts 或 App.tsx引入样式
```js
import "highlight.js/styles/github.css"; // GitHub 风格
```

4. 滚动到底部
```js
/ 渲染后执行；只有内容高度变了才滚底部，不会因输入光标闪动
  useLayoutEffect(() => {
    const el = listRef.current;
    if (!el) return;

    const h = el.scrollHeight;
    if (h !== lastHeightRef.current) {
      el.scrollTop = h; // 等价于滚到底
      lastHeightRef.current = h;
    }
  }); // ✅ 无依赖，不会触发 biomelint 的 useExhaustiveDependencies
```