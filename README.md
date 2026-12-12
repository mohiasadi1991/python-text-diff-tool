import difflib
from pathlib import Path


def read_file(path):
  try:
      return path.read_text(encoding="utf-8").splitlines()
  except OSError as error:
      print(f"Could not read {path}: {error}")
      return None


def compare_texts(file1, file2):
  text1 = read_file(file1)
  text2 = read_file(file2)

  if text1 is None or text2 is None:
      return None

  differences = list(difflib.unified_diff(
      text1,
      text2,
      fromfile=file1.name,
      tofile=file2.name,
      lineterm=""
  ))

  return differences, text1, text2


def show_summary(text1, text2):
  added = len(list(difflib.ndiff(text1, text2)))
  added_lines = sum(1 for line in difflib.ndiff(text1, text2)
                    if line.startswith("+ "))
  removed_lines = sum(1 for line in difflib.ndiff(text1, text2)
                      if line.startswith("- "))

  print("\n=== Comparison Summary ===")
  print(f"Lines in first file: {len(text1)}")
  print(f"Lines in second file: {len(text2)}")
  print(f"Added lines: {added_lines}")
  print(f"Removed lines: {removed_lines}")


def save_report(differences):
  report = Path("comparison_report.txt")

  report.write_text(
      "\n".join(differences) if differences
      else "The two files are identical.",
      encoding="utf-8"
  )

  print(f"\nReport saved to: {report.resolve()}")


def main():
  print("=== Python Text Diff Tool ===")

  first = Path(input("First file path: ").strip()).expanduser()
  second = Path(input("Second file path: ").strip()).expanduser()

  if not first.is_file() or not second.is_file():
      print("Error: One or both files do not exist.")
      return

  result = compare_texts(first, second)

  if result is None:
      return

  differences, text1, text2 = result

  show_summary(text1, text2)

  print("\n=== Differences ===")

  if differences:
      print("\n".join(differences))
  else:
      print("The two files are identical!")

  choice = input("\nSave comparison report? (y/n): ").lower()

  if choice == "y":
      save_report(differences)

  print("\nComparison completed!")


if __name__ == "__main__":
  main()
