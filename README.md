import Navbar from "../components/Navbar";

export default function Home() {
  return (
    <>
      <Navbar />
      <h1>Welcome to HelpNest</h1>
      <p>Donate essentials and help people in need</p>
    </>
  );
}

import Link from "next/link";

export default function Navbar() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/donate">Donate</Link>
      <Link href="/request">Request</Link>
      <Link href="/login">Login</Link>
    </nav>
  );
}

import DonationForm from "../components/DonationForm";

export default function Donate() {
  return (
    <div>
      <h2>Donate Items</h2>
      <DonationForm />
    </div>
  );
}

import { useState } from "react";

export default function DonationForm() {
  const [item, setItem] = useState("");
  const [quantity, setQuantity] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(`Donated ${quantity} of ${item}`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        placeholder="Item"
        value={item}
        onChange={(e) => setItem(e.target.value)}
      />
      <input
        type="number"
        placeholder="Quantity"
        value={quantity}
        onChange={(e) => setQuantity(e.target.value)}
      />
      <button type="submit">Donate</button>
    </form>
  );
}

const express = require("express");
const mongoose = require("mongoose");
const cors = require("cors");

const app = express();
app.use(cors());
app.use(express.json());

mongoose.connect("mongodb://localhost:27017/helpnest");

const Donation = mongoose.model("Donation", {
  item: String,
  quantity: Number,
});

app.post("/donate", async (req, res) => {
  const donation = new Donation(req.body);
  await donation.save();
  res.send("Donation saved");
});

app.get("/donations", async (req, res) => {
  const data = await Donation.find();
  res.json(data);
});

app.listen(5000, () => console.log("Server running"));

await fetch("http://localhost:5000/donate", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ item, quantity }),
});
