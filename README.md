# Compresso

Compresso is a full-stack web application for compressing and decompressing files using Huffman Coding, Run-Length Encoding (RLE), and LZ77.

Upload a file, choose an algorithm, view compression statistics and visualizations, then download the processed file.

**Live demo:** https://compresso-psi.vercel.app/  
**Backend API:** https://compresso-rku9.onrender.com/

## Screenshots

### Home page

![Compresso home page](https://github.com/user-attachments/assets/1bc942c1-062c-4c54-8fd5-16da13cc6164)


### File Analysis interface

![Compresso Algorithm Analysis](https://github.com/user-attachments/assets/ea63a033-d6e8-42b2-a3d4-0ffe4da4988d)


## Features

- Upload files up to 50 MB
- Compress and decompress files
- Choose between Huffman Coding, RLE, and LZ77
- View compression ratio, original size, compressed size, and processing time
- Visualize compression results with charts
- Download compressed or decompressed files
- Drag-and-drop upload interface
- Dark and light mode
- Algorithm explanations and use-case guidance

## Compression algorithms

| Algorithm | Best for | How it works |
|---|---|---|
| Huffman Coding | Text files and source code | Assigns shorter binary codes to more frequent characters |
| Run-Length Encoding (RLE) | Data with repeated patterns | Replaces consecutive repeated values with a count and value |
| LZ77 | General-purpose compression | Uses a sliding window to replace repeated sequences with references |

All three algorithms are implemented from scratch in the backend.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Charts | Chart.js, React Chart.js 2 |
| Backend | NestJS, TypeScript, Express, Multer |
| Compression | Custom Huffman, RLE, and LZ77 implementations |

## Project structure

```text
.
├── client/                 # React frontend<img width="1454" height="783" alt="Screenshot 2026-11-30 at 9 11 48 PM" src="https://github.com/user-attachments/assets/6c92c200-13b9-4311-8487-c06717ee9c40" />

│   └── src/
│       ├── components/
│       ├── types/
│       └── utils/
├── server/                 # NestJS backend
│   └── src/
│       ├── compression/
│       ├── file/
│       ├── app.module.ts
│       └── main.ts
└── README.md
```

## Getting started

### Prerequisites

- Node.js 18 or later
- npm

### 1. Clone the repository

```bash
git clone https://github.com/arnavkirti/Compresso.git
cd Compresso
```

### 2. Install backend dependencies

```bash
cd server
npm install
```

### 3. Install frontend dependencies

```bash
cd ../client
npm install
```

### 4. Start the backend

From the repository root:

```bash
cd server
npm run start:dev
```

The backend runs at:

```text
http://localhost:3000
```

### 5. Start the frontend

In a new terminal, from the repository root:

```bash
cd client
npm run dev
```

Open:

```text
http://localhost:5173
```

## How to use

1. Open the application.
2. Drag and drop a file, or click the upload area to select one.
3. Choose a compression algorithm: Huffman, RLE, or LZ77.
4. Click **Compress File**.
5. Review the compression statistics and charts.
6. Download the compressed file.
7. Upload the compressed file again and choose decompression to verify the result.

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/files/compress` | Compress an uploaded file |
| `POST` | `/api/files/decompress` | Decompress a processed file |
| `GET` | `/api/files/download/:type/:filename` | Download a processed file |
| `GET` | `/api/files/algorithms` | Get available algorithms and descriptions |

### Compression request

Send a multipart form request with:

| Field | Type | Description |
|---|---|---|
| `file` | File | The file to compress |
| `algorithm` | String | `huffman`, `rle`, or `lz77` |

### Example response

```json
{
  "success": true,
  "data": {
    "originalSize": 1024,
    "compressedSize": 512,
    "compressionRatio": 50.0,
    "algorithm": "huffman",
    "metadata": {
      "processingTime": 15
    }
  }
}
```

## Deployment

- **Frontend:** https://compresso-psi.vercel.app/
- **Backend:** https://compresso-rku9.onrender.com/

## Roadmap

- [ ] Add compression benchmarks across file types
- [ ] Add batch file compression
- [ ] Add compression history
- [ ] Add automated tests
- [ ] Add Docker support
- [ ] Improve error handling for very large files

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Open a pull request with a clear description

## Author

Built by [Arnav Kirti](https://github.com/arnavkirti).
