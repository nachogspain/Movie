<a href="/movies">Back</a>
<h2>Add a Movie</h2>

<form method="POST">
  <label for="title">Name</label>
  <input type="text" id="title" name="title" required />

  <label for="year">Year</label>
  <input type="number" id="year" name="year" required />

  <label for="length">Length</label>
  <input type="text" id="length" name="length" placeholder="z.B. 114 Minuten" required />

  <button type="submit">Add Movie</button>
</form>

<style>
  form {
    display: flex;
    flex-direction: column;
    gap: 0.5em;
    max-width: 400px;
    margin-top: 1em;
  }
  input {
    padding: 0.4em;
  }
  button {
    margin-top: 0.5em;
    padding: 0.4em 1em;
  }
</style>
