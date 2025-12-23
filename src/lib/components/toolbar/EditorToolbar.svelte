<script lang="ts">
  import { Button, ButtonGroup, Dropdown, DropdownItem, Toolbar, ToolbarButton, ToolbarGroup } from 'flowbite-svelte';
  import type { Editor } from '@tiptap/core';
  import html2canvas from 'html2canvas';
  import jsPDF from 'jspdf';

  export let editor: Editor;
  export let showPageFrame: boolean = true;

  // Text formatting functions
  const toggleBold = () => editor.chain().focus().toggleBold().run();
  const toggleItalic = () => editor.chain().focus().toggleItalic().run();
  const toggleUnderline = () => editor.chain().focus().toggleUnderline().run();
  const toggleStrike = () => editor.chain().focus().toggleStrike().run();
  const toggleCode = () => editor.chain().focus().toggleCode().run();
  const toggleCodeBlock = () => editor.chain().focus().toggleCodeBlock().run();
  const toggleBlockquote = () => editor.chain().focus().toggleBlockquote().run();
  const toggleSuperscript = () => editor.chain().focus().toggleSuperscript().run();
  const toggleSubscript = () => editor.chain().focus().toggleSubscript().run();

  // Heading functions
  const setHeading = (level: 1 | 2 | 3 | 4 | 5 | 6) => {
    editor.chain().focus().toggleHeading({ level }).run();
  };
  const setParagraph = () => editor.chain().focus().setParagraph().run();

  // Alignment functions
  const setAlign = (alignment: 'left' | 'center' | 'right' | 'justify') => {
    editor.chain().focus().setTextAlign(alignment).run();
  };

  // List functions
  const toggleBulletList = () => editor.chain().focus().toggleBulletList().run();
  const toggleOrderedList = () => editor.chain().focus().toggleOrderedList().run();

  // Color functions
  const setColor = (color: string) => {
    editor.chain().focus().setColor(color).run();
  };
  const setHighlight = (color: string) => {
    editor.chain().focus().setHighlight({ color }).run();
  };

  // Font functions
  const setFontFamily = (font: string) => {
    editor.chain().focus().setFontFamily(font).run();
  };

  // Link functions
  const setLink = () => {
    const url = window.prompt('Enter URL:');
    if (url) {
      editor.chain().focus().setLink({ href: url }).run();
    }
  };
  const unsetLink = () => editor.chain().focus().unsetLink().run();

  // Image functions
  const addImage = () => {
    const url = window.prompt('Enter image URL:');
    if (url) {
      editor.chain().focus().setImage({ src: url }).run();
    }
  };

  // Table functions
  const insertTable = () => {
    editor.chain().focus().insertTable({ rows: 3, cols: 3, withHeaderRow: true }).run();
  };

  // Export functions
  const exportToPDF = async () => {
    if (!editor) return;
    
    try {
      const editorElement = editor.view.dom as HTMLElement;
      const canvas = await html2canvas(editorElement, {
        scale: 2,
        backgroundColor: '#ffffff',
        useCORS: true
      });
      
      const imgData = canvas.toDataURL('image/png');
      const pdf = new jsPDF('p', 'mm', 'a4');
      const pageWidth = pdf.internal.pageSize.getWidth();
      const pageHeight = pdf.internal.pageSize.getHeight();
      
      const imgWidth = pageWidth - 20; // 10mm margin on each side
      const imgHeight = (canvas.height * imgWidth) / canvas.width;
      
      let heightLeft = imgHeight;
      let position = 10;
      
      pdf.addImage(imgData, 'PNG', 10, position, imgWidth, imgHeight);
      heightLeft -= pageHeight;
      
      while (heightLeft >= 0) {
        position = heightLeft - imgHeight + 10;
        pdf.addPage();
        pdf.addImage(imgData, 'PNG', 10, position, imgWidth, imgHeight);
        heightLeft -= pageHeight;
      }
      
      pdf.save('document.pdf');
    } catch (error) {
      console.error('Error exporting to PDF:', error);
      alert('Failed to export to PDF. Please try again.');
    }
  };

  const exportToHTML = () => {
    if (!editor) return;
    
    const htmlContent = editor.getHTML();
    const blob = new Blob([htmlContent], { type: 'text/html' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = 'document.html';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);
  };

  // Active state helpers
  $: isBold = editor?.isActive('bold') ?? false;
  $: isItalic = editor?.isActive('italic') ?? false;
  $: isUnderline = editor?.isActive('underline') ?? false;
  $: isStrike = editor?.isActive('strike') ?? false;
  $: isCode = editor?.isActive('code') ?? false;
  $: isCodeBlock = editor?.isActive('codeBlock') ?? false;
  $: isBlockquote = editor?.isActive('blockquote') ?? false;
  $: isBulletList = editor?.isActive('bulletList') ?? false;
  $: isOrderedList = editor?.isActive('orderedList') ?? false;
</script>

<div class="border-b border-gray-200 dark:border-gray-700 bg-white dark:bg-gray-800 p-2 rounded-t-lg">
  <Toolbar embedded>
    <!-- Text Formatting Group -->
    <ToolbarGroup>
      <ToolbarButton onclick={toggleBold} class={isBold ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M8 5h4.5a3.5 3.5 0 1 1 0 7H8m0-7v7m0-7H6m2 7h6.5a3.5 3.5 0 1 1 0 7H8m0-7v7m0 0H6"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={toggleItalic} class={isItalic ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M8.874 19 15.017 5M6 19h6.33m-.66-14H18"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={toggleUnderline} class={isUnderline ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M6 19h12M8 5v9a4 4 0 0 0 8 0V5M6 5h4m4 0h4"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={toggleStrike} class={isStrike ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M7 6.2V5h12v1.2M7 19h6m.2-14-1.677 6.523M9.6 19l1.029-4M5 5l6.523 6.523M19 19l-7.477-7.477"/>
        </svg>
      </ToolbarButton>
    </ToolbarGroup>

    <div class="w-px h-6 bg-gray-300 dark:bg-gray-600 mx-1"></div>

    <!-- Headings Dropdown -->
    <ToolbarGroup>
      <Button size="sm">
        Format
        <svg class="w-2.5 h-2.5 ms-1.5" fill="none" viewBox="0 0 10 6">
          <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="m1 1 4 4 4-4"/>
        </svg>
      </Button>
      <Dropdown>
        <DropdownItem onclick={setParagraph}>Paragraph</DropdownItem>
        <DropdownItem onclick={() => setHeading(1)}>Heading 1</DropdownItem>
        <DropdownItem onclick={() => setHeading(2)}>Heading 2</DropdownItem>
        <DropdownItem onclick={() => setHeading(3)}>Heading 3</DropdownItem>
        <DropdownItem onclick={() => setHeading(4)}>Heading 4</DropdownItem>
      </Dropdown>
    </ToolbarGroup>

    <div class="w-px h-6 bg-gray-300 dark:bg-gray-600 mx-1"></div>

    <!-- Text Color Dropdown -->
    <ToolbarGroup>
      <Button size="sm">
        Color
        <svg class="w-2.5 h-2.5 ms-1.5" fill="none" viewBox="0 0 10 6">
          <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="m1 1 4 4 4-4"/>
        </svg>
      </Button>
      <Dropdown>
        <DropdownItem onclick={() => setColor('#000000')}>Black</DropdownItem>
        <DropdownItem onclick={() => setColor('#EF4444')}>Red</DropdownItem>
        <DropdownItem onclick={() => setColor('#3B82F6')}>Blue</DropdownItem>
        <DropdownItem onclick={() => setColor('#10B981')}>Green</DropdownItem>
        <DropdownItem onclick={() => setColor('#F59E0B')}>Orange</DropdownItem>
        <DropdownItem onclick={() => setColor('#8B5CF6')}>Purple</DropdownItem>
      </Dropdown>
    </ToolbarGroup>

    <!-- Highlight Dropdown -->
    <ToolbarGroup>
      <Button size="sm">
        Highlight
        <svg class="w-2.5 h-2.5 ms-1.5" fill="none" viewBox="0 0 10 6">
          <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="m1 1 4 4 4-4"/>
        </svg>
      </Button>
      <Dropdown>
        <DropdownItem onclick={() => setHighlight('#FEF08A')}>Yellow</DropdownItem>
        <DropdownItem onclick={() => setHighlight('#BBF7D0')}>Green</DropdownItem>
        <DropdownItem onclick={() => setHighlight('#BFDBFE')}>Blue</DropdownItem>
        <DropdownItem onclick={() => setHighlight('#FBCFE8')}>Pink</DropdownItem>
        <DropdownItem onclick={() => setHighlight('#FED7AA')}>Orange</DropdownItem>
      </Dropdown>
    </ToolbarGroup>

    <!-- Font Family Dropdown -->
    <ToolbarGroup>
      <Button size="sm">
        Font
        <svg class="w-2.5 h-2.5 ms-1.5" fill="none" viewBox="0 0 10 6">
          <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="m1 1 4 4 4-4"/>
        </svg>
      </Button>
      <Dropdown>
        <DropdownItem onclick={() => setFontFamily('Inter, sans-serif')}>Default</DropdownItem>
        <DropdownItem onclick={() => setFontFamily('serif')}>Serif</DropdownItem>
        <DropdownItem onclick={() => setFontFamily('monospace')}>Monospace</DropdownItem>
        <DropdownItem onclick={() => setFontFamily('cursive')}>Cursive</DropdownItem>
      </Dropdown>
    </ToolbarGroup>

    <div class="w-px h-6 bg-gray-300 dark:bg-gray-600 mx-1"></div>

    <!-- Alignment Group -->
    <ToolbarGroup>
      <ToolbarButton onclick={() => setAlign('left')}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M6 6h8m-8 4h12M6 14h8m-8 4h12"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={() => setAlign('center')}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M8 6h8M6 10h12M8 14h8M6 18h12"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={() => setAlign('right')}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M18 6h-8m8 4H6m12 4h-8m8 4H6"/>
        </svg>
      </ToolbarButton>
    </ToolbarGroup>

    <div class="w-px h-6 bg-gray-300 dark:bg-gray-600 mx-1"></div>

    <!-- List Group -->
    <ToolbarGroup>
      <ToolbarButton onclick={toggleBulletList} class={isBulletList ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M9 8h10M9 12h10M9 16h10M4.99 8H5m-.02 4h.01m0 4H5"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={toggleOrderedList} class={isOrderedList ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M12 6h8m-8 6h8m-8 6h8M4 16a2 2 0 1 1 3.321 1.5L4 20h5M4 5l2-1v6m-2 0h4"/>
        </svg>
      </ToolbarButton>
    </ToolbarGroup>

    <div class="w-px h-6 bg-gray-300 dark:bg-gray-600 mx-1"></div>

    <!-- Insert Group -->
    <ToolbarGroup>
      <ToolbarButton onclick={setLink}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M13.213 9.787a3.391 3.391 0 0 0-4.795 0l-3.425 3.426a3.39 3.39 0 0 0 4.795 4.794l.321-.304m-.321-4.49a3.39 3.39 0 0 0 4.795 0l3.424-3.426a3.39 3.39 0 0 0-4.794-4.795l-1.028.961"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={addImage}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="m3 16 5-7 6 6.5m6.5 2.5L16 13l-4.286 6M14 10h.01M4 19h16a1 1 0 0 0 1-1V6a1 1 0 0 0-1-1H4a1 1 0 0 0-1 1v12a1 1 0 0 0 1 1Z"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={insertTable}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M3 6h18M3 10h18M3 14h18M8 6v12M16 6v12"/>
        </svg>
      </ToolbarButton>
    </ToolbarGroup>

    <div class="w-px h-6 bg-gray-300 dark:bg-gray-600 mx-1"></div>

    <!-- Advanced Formatting Group -->
    <ToolbarGroup>
      <ToolbarButton onclick={toggleCode} class={isCode ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M13 8l4 4-4 4M7 8l-4 4 4 4m5-12l4 2.5v7l-4 2.5-4-2.5v-7L12 4z"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={toggleCodeBlock} class={isCodeBlock ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M4 4h12v12H4V4zm2 2v8h8V6H6zm2 2h4v4H8V8z"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={toggleBlockquote} class={isBlockquote ? 'bg-gray-200 dark:bg-gray-600' : ''}>
        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
          <path d="M3 5h2v2H3V5zm4 0h10v2H7V5zm-4 6h2v2H3v-2zm4 0h10v2H7v-2zm-4 6h2v2H3v-2zm4 0h10v2H7v-2z"/>
        </svg>
      </ToolbarButton>
      <ToolbarButton onclick={toggleSuperscript}>
        x²
      </ToolbarButton>
      <ToolbarButton onclick={toggleSubscript}>
        x₂
      </ToolbarButton>
    </ToolbarGroup>

    <div class="w-px h-6 bg-gray-300 dark:bg-gray-600 mx-1"></div>

    <!-- Export & View Controls -->
    <ToolbarGroup>
      <Button size="sm" onclick={exportToPDF}>
        PDF
      </Button>
      <Button size="sm" onclick={exportToHTML}>
        HTML
      </Button>
      <Button size="sm" onclick={() => showPageFrame = !showPageFrame}>
        {#if showPageFrame}
          Hide Frame
        {:else}
          Show Frame
        {/if}
      </Button>
    </ToolbarGroup>
  </Toolbar>
</div>
