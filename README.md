This n8n workflow automatically fetches the latest news, selects the most viral-worthy article, generates a LinkedIn-style post, creates an illustrative image, and sends it via email. It combines AI content generation, automation, and visual storytelling.
<img width="1002" height="338" alt="image" src="https://github.com/user-attachments/assets/c4ef4b9b-5560-4f58-b575-cb196f75be8d" />
<section>
  <h3>Node Breakdown</h3>
  <ul>
    <li><strong>Schedule Trigger</strong> &rarr; Runs the workflow daily at a specific time.</li>
    <li><strong>RSS Feed Read (world / banglaNews)</strong> &rarr; Pulls news from global and local RSS feeds.</li>
    <li><strong>Merge</strong> &rarr; Combines multiple RSS sources into a single stream.</li>
    <li><strong>Filter</strong> &rarr; Selects only today’s news articles.</li>
    <li><strong>Code (Combine JSON To Single Item)</strong> &rarr; Consolidates all articles into a structured array.</li>
    <li><strong>OpenAI (Find Best Article)</strong> &rarr; Chooses the single most viral-worthy article in JSON format.</li>
    <li><strong>Code</strong> &rarr; Parses OpenAI output into structured fields.</li>
    <li><strong>OpenAI</strong> &rarr; Generates a professional LinkedIn-style post based on the selected article.</li>
    <li><strong>Download Photo (Google Drive)</strong> &rarr; Retrieves reference or placeholder image if needed.</li>
    <li><strong>Create Image (OpenAI Image API)</strong> &rarr; Generates a visually engaging illustration based on the article.</li>
    <li><strong>Convert to File</strong> &rarr; Converts the generated image into a binary file.</li>
    <li><strong>Gmail</strong> &rarr; Sends the post content and generated image to a designated email address.</li>
  </ul>
</section>


