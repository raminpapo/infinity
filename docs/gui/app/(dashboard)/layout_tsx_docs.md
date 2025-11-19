# Documentation: layout.tsx

## File Metadata

- **Path:** `gui/app/(dashboard)/layout.tsx`
- **Size:** 5,757 bytes
- **Lines:** 173
- **Type:** text
- **Encoding:** utf-8
- **MIME Type:** None

## Source Code

```
import { Home, Settings } from 'lucide-react';
import Link from 'next/link';

import {
  Tooltip,
  TooltipContent,
  TooltipTrigger
} from '@/components/ui/tooltip';
import { Analytics } from '@vercel/analytics/react';
import { NavItem } from './nav-item';
import Providers from './providers';
import DatabaseIcon from '/public/database.svg';
import Logo from '/public/logo.svg';

export default function DashboardLayout({
  children
}: {
  children: React.ReactNode;
}) {
  return (
    <Providers>
      <main className="flex min-h-screen w-full flex-col bg-muted/40">
        <DesktopNav />
        <div className="flex flex-col sm:gap-4 sm:py-4 sm:pl-14">
          {/* <header className="sticky top-0 z-30 flex h-14 items-center gap-4 border-b bg-background px-4 sm:static sm:h-auto sm:border-0 sm:bg-transparent sm:px-6">
            <MobileNav />
            <DashboardBreadcrumb />
            <SearchInput />
            <User />
          </header> */}
          <main className="grid flex-1 items-start gap-2 p-4 sm:px-6 sm:py-0 md:gap-4 bg-muted/40">
            {children}
          </main>
        </div>
        <Analytics />
      </main>
    </Providers>
  );
}

function DesktopNav() {
  return (
    <aside className="fixed inset-y-0 left-0 z-10 hidden w-14 flex-col border-r bg-background sm:flex">
      <nav className="flex flex-col items-center gap-4 px-2 sm:py-5">
        <Link
          href="https://github.com/infiniflow"
          className="group flex h-9 shrink-0 items-center justify-center gap-2 rounded-full text-lg font-semibold text-primary-foreground md:h-8  md:text-base"
        >
          <Logo></Logo>
          {/* <span className="sr-only">Acme Inc</span> */}
        </Link>

        <NavItem href="/" label="Dashboard">
          <Home className="h-5 w-5" />
        </NavItem>

        <NavItem href="/database" label="Databases">
          <DatabaseIcon className="h-5 w-5" />
        </NavItem>

        {/* <NavItem href="/tables" label="Tables">
          <TableIcon className="h-5 w-5" />
        </NavItem>

        <NavItem href="/customers" label="Customers">
          <Users2 className="h-5 w-5" />
        </NavItem>

        <NavItem href="#" label="Analytics">
          <LineChart className="h-5 w-5" />
        </NavItem> */}
      </nav>
      <nav className="mt-auto flex flex-col items-center gap-4 px-2 sm:py-5">
        <Tooltip>
          <TooltipTrigger asChild>
            <Link
              href="#"
              className="flex h-9 w-9 items-center justify-center rounded-lg text-muted-foreground transition-colors hover:text-foreground md:h-8 md:w-8"
            >
              <Settings className="h-5 w-5" />
              <span className="sr-only">Settings</span>
            </Link>
          </TooltipTrigger>
          <TooltipContent side="right">Settings</TooltipContent>
        </Tooltip>
      </nav>
    </aside>
  );
}

// function MobileNav() {
//   return (
//     <Sheet>
//       <SheetTrigger asChild>
//         <Button size="icon" variant="outline" className="sm:hidden">
//           <PanelLeft className="h-5 w-5" />
//           <span className="sr-only">Toggle Menu</span>
//         </Button>
//       </SheetTrigger>
//       <SheetContent side="left" className="sm:max-w-xs">
//         <nav className="grid gap-6 text-lg font-medium">
//           <Link
//             href="#"
//             className="group flex h-10 w-10 shrink-0 items-center justify-center gap-2 rounded-full bg-primary text-lg font-semibold text-primary-foreground md:text-base"
//           >
//             <Package2 className="h-5 w-5 transition-all group-hover:scale-110" />
//             <span className="sr-only">Vercel</span>
//           </Link>
//           <Link
//             href="#"
//             className="flex items-center gap-4 px-2.5 text-muted-foreground hover:text-foreground"
//           >
//             <Home className="h-5 w-5" />
//             Dashboard
//           </Link>
//           <Link
//             href="#"
//             className="flex items-center gap-4 px-2.5 text-muted-foreground hover:text-foreground"
//           >
//             <ShoppingCart className="h-5 w-5" />
//             Orders
//           </Link>
//           <Link
//             href="#"
//             className="flex items-center gap-4 px-2.5 text-foreground"
//           >
//             <Package className="h-5 w-5" />
//             Products
//           </Link>
//           <Link
//             href="#"
//             className="flex items-center gap-4 px-2.5 text-muted-foreground hover:text-foreground"
//           >
//             <Users2 className="h-5 w-5" />
//             Customers
//           </Link>
//           <Link
//             href="#"
//             className="flex items-center gap-4 px-2.5 text-muted-foreground hover:text-foreground"
//           >
//             <LineChart className="h-5 w-5" />
//             Settings
//           </Link>
//         </nav>
//       </SheetContent>
//     </Sheet>
//   );
// }

// function DashboardBreadcrumb() {
//   return (
//     <Breadcrumb className="hidden md:flex">
//       <BreadcrumbList>
//         <BreadcrumbItem>
//           <BreadcrumbLink asChild>
//             <Link href="#">Dashboard</Link>
//           </BreadcrumbLink>
//         </BreadcrumbItem>
//         <BreadcrumbSeparator />
//         <BreadcrumbItem>
//           <BreadcrumbLink asChild>
//             <Link href="#">Products</Link>
//           </BreadcrumbLink>
//         </BreadcrumbItem>
//         <BreadcrumbSeparator />
//         <BreadcrumbItem>
//           <BreadcrumbPage>All Products</BreadcrumbPage>
//         </BreadcrumbItem>
//       </BreadcrumbList>
//     </Breadcrumb>
//   );
// }

```



## Overview

Source file containing 496 words across 173 lines.

## Detailed Analysis

- Contains 4 function definition(s)
- Contains 8 import/include statement(s)

## Keywords Extracted

Total keywords: 129

See `layout_tsx_kw.md` for detailed keyword index.

## Related Files

- `lucide-react`
- `next/link`
- `@vercel/analytics/react`
- `./nav-item`
- `./providers`
- `/public/database.svg`
- `/public/logo.svg`

## Testing & Usage

Refer to project documentation for usage instructions.

---
*Generated by Repo Book Generator v1.0.0*
