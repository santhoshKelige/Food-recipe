import React, { useState } from "react";

export default function App() {
  const [results, setResults] = useState([]);
  const [selectedIngredient, setSelectedIngredient] = useState("");
  const [mood, setMood] = useState("All"); // Veg | Non-Veg | All
  const [name, setName] = useState(""); // 🔹 new state for Taylor's name

  // 🔹 Ingredient options with type
  const ingredientOptions = [
    { name: "Chicken", image: "https://www.themealdb.com/images/ingredients/Chicken.png", type: "Non-Veg" },
    { name: "Beef", image: "https://www.themealdb.com/images/ingredients/Beef.png", type: "Non-Veg" },
    { name: "Fish", image: "https://www.themealdb.com/images/ingredients/Salmon.png", type: "Non-Veg" },
    { name: "Egg", image: "https://www.themealdb.com/images/ingredients/Egg.png", type: "Veg" },
    { name: "Potato", image: "https://www.themealdb.com/images/ingredients/Potato.png", type: "Veg" },
    { name: "Pasta", image: "https://www.themealdb.com/images/ingredients/Pasta.png", type: "Veg" },
    { name: "Tomato", image: "https://www.themealdb.com/images/ingredients/Tomato.png", type: "Veg" },
  ];

  // 🔹 Fetch recipes
  const fetchRecipes = async (ingredient) => {
    setSelectedIngredient(ingredient);
    const url = `https://www.themealdb.com/api/json/v1/1/filter.php?i=${ingredient}`;
    const res = await fetch(url);
    const data = await res.json();

    // add random cooking time
    const mealsWithTime = (data.meals || []).map((meal) => ({
      ...meal,
      cookingTime: Math.floor(Math.random() * 111) + 10, // 10–120 min
    }));

    setResults(mealsWithTime);
  };

  // 🔹 Filter ingredients by mood
  const filteredIngredients =
    mood === "All"
      ? ingredientOptions
      : ingredientOptions.filter((item) => item.type === mood);

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      {/* 🔹 Ask for Taylor's name */}
      <div className="flex justify-center gap-2 mb-6">
        <input
          type="text"
          placeholder="Enter your name..."
          value={name}
          onChange={(e) => setName(e.target.value)}
          className="border p-2 rounded w-64"
        />
      </div>

      {/* 🔹 Personalized greeting */}
      <h1 className="text-2xl font-bold text-center mb-6">
        👋 {name ? `Hello ${name}, what do you feel like today?` : "What do you feel like today?"}
      </h1>

      {/* 🔹 Mood Selector */}
      <div className="flex justify-center gap-4 mb-8">
        <button
          className={`px-4 py-2 rounded ${mood === "All" ? "bg-blue-600 text-white" : "bg-gray-200"}`}
          onClick={() => setMood("All")}
        >
          All
        </button>
        <button
          className={`px-4 py-2 rounded ${mood === "Veg" ? "bg-green-600 text-white" : "bg-gray-200"}`}
          onClick={() => setMood("Veg")}
        >
          Veg 🥦
        </button>
        <button
          className={`px-4 py-2 rounded ${mood === "Non-Veg" ? "bg-red-600 text-white" : "bg-gray-200"}`}
          onClick={() => setMood("Non-Veg")}
        >
          Non-Veg 🍗
        </button>
      </div>

      {/* 🔹 Ingredient options */}
      <div className="grid grid-cols-2 md:grid-cols-3 gap-4 mb-8">
        {filteredIngredients.map((item) => (
          <div
            key={item.name}
            className="bg-white p-4 rounded shadow hover:shadow-lg transition flex flex-col items-center"
          >
            <img src={item.image} alt={item.name} className="w-16 h-16 mb-2" />
            <p className="text-center font-semibold text-sm mb-2">{item.name}</p>
            <button
              onClick={() => fetchRecipes(item.name)}
              className="bg-blue-500 text-white px-3 py-1 rounded text-sm hover:bg-blue-600 transition"
            >
              Cook with {item.name}
            </button>
          </div>
        ))}
      </div>

      {/* 🔹 Recipes for chosen ingredient */}
      {selectedIngredient && (
        <h2 className="text-xl font-semibold mb-4 text-center">
          Recipes with {selectedIngredient} 🍲
        </h2>
      )}

      <div className="grid gap-4 md:grid-cols-2">
        {results.map((meal) => (
          <div key={meal.idMeal} className="bg-white p-4 rounded shadow">
            <a
              href={`https://www.themealdb.com/meal/${meal.idMeal}`}
              target="_blank"
              rel="noopener noreferrer"
            >
              <img
                src={meal.strMealThumb}
                alt={meal.strMeal}
                className="rounded-lg mb-2"
              />
              <h3 className="font-semibold">{meal.strMeal}</h3>
            </a>
            <p className="text-gray-600">⏱ {meal.cookingTime} minutes</p>
          </div>
        ))}
      </div>
    </div>
  );
}
