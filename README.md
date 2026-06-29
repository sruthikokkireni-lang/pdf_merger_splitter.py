# pdf_merger_splitter.py
from PyPDF2 import PdfMerger, PdfReader, PdfWriter

def merge_pdfs(input_files, output_file):
    merger = PdfMerger()
    for pdf in input_files:
        merger.append(pdf)
    merger.write(output_file)
    merger.close()
    print(f"Merged PDF saved as: {output_file}")

def split_pdf(input_file):
    reader = PdfReader(input_file)
    for i, page in enumerate(reader.pages):
        writer = PdfWriter()
        writer.add_page(page)
        output = f"page_{i+1}.pdf"
        with open(output, "wb") as f:
            writer.write(f)
        print(f"Created: {output}")

if __name__ == "__main__":
    pdfs = ["file1.pdf", "file2.pdf"]  # Replace with your PDF file names
    merge_pdfs(pdfs, "merged_output.pdf")
    split_pdf("merged_output.pdf")
